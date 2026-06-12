import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;

public class Main {
    public static void main(String[] args) {
        JFrame frame = new JFrame("Любимый цвет");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(400, 200);
        frame.setLocationRelativeTo(null);
        frame.setLayout(new GridLayout(5, 1, 10, 10));

        // Выпадающий список с цветами
        String[] colors = {"Красный", "Синий", "Зелёный", "Жёлтый", "Фиолетовый"};
        JComboBox<String> comboBox = new JComboBox<>(colors);
        comboBox.setSelectedIndex(0);

        // Чекбокс для ввода своего цвета
        JCheckBox customCheckBox = new JCheckBox("Свой цвет");

        // Текстовое поле для ввода своего цвета
        JTextField customTextField = new JTextField(15);
        customTextField.setEnabled(false); // изначально недоступно

        // Кнопка "Ответить"
        JButton answerButton = new JButton("Ответить");

        // Надпись для вывода ответа
        JLabel answerLabel = new JLabel("Ответ: ");

        // Обработчик чекбокса: разрешает/запрещает текстовое поле
        customCheckBox.addItemListener(new ItemListener() {
            @Override
            public void itemStateChanged(ItemEvent e) {
                boolean selected = (e.getStateChange() == ItemEvent.SELECTED);
                customTextField.setEnabled(selected);
                if (selected) {
                    customTextField.requestFocus();
                } else {
                    // Если чекбокс снят, очищаем текстовое поле (опционально)
                    customTextField.setText("");
                }
            }
        });

        // Обработчик кнопки "Ответить"
        answerButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                String chosenColor;
                if (customCheckBox.isSelected() && !customTextField.getText().trim().isEmpty()) {
                    chosenColor = customTextField.getText().trim();
                } else {
                    chosenColor = (String) comboBox.getSelectedItem();
                }
                answerLabel.setText("Ответ: " + chosenColor);
            }
        });

        // Размещение компонентов на панели
        JPanel panel = new JPanel(new GridLayout(5, 1, 5, 5));
        panel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        panel.add(new JLabel("Выберите любимый цвет:"));
        panel.add(comboBox);
        panel.add(customCheckBox);
        panel.add(customTextField);
        panel.add(answerButton);
        panel.add(answerLabel);

        frame.add(panel);
        frame.setVisible(true);
    }
}
