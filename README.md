# 🎮 Jogo da Velha em React

Um jogo da velha interativo desenvolvido em React com histórico de jogadas e interface moderna.

## 📋 Sobre o Projeto

Este projeto implementa o clássico jogo da velha (tic-tac-toe) usando React. O jogo permite que dois jogadores se alternem entre X e O, detecta automaticamente o vencedor e mantém um histórico completo de todas as jogadas, permitindo voltar a qualquer momento anterior do jogo.

## ✨ Funcionalidades

- 🎯 **Jogo Completo**: Implementação completa das regras do jogo da velha
- 🔄 **Alternância de Jogadores**: Troca automática entre jogadores X e O
- 🏆 **Detecção de Vencedor**: Identifica automaticamente quando há um vencedor
- 📚 **Histórico de Jogadas**: Mantém registro de todas as jogadas realizadas
- ⏮️ **Voltar no Tempo**: Permite retornar a qualquer jogada anterior
- 🎨 **Interface Moderna**: Design limpo e responsivo
- ✨ **Efeitos Visuais**: Hover effects e feedback visual

## 🚀 Como Executar

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn

### Instalação e Execução

1. **Clone o repositório** (se aplicável):
   ```bash
   git clone [url-do-repositorio]
   cd react_tic_tac_toe
   ```

2. **Instale as dependências**:
   ```bash
   npm install
   ```

3. **Execute o projeto**:
   ```bash
   npm start
   ```

4. **Acesse no navegador**:
   Abra [http://localhost:3000](http://localhost:3000) para ver o jogo funcionando.

## 🛠️ Scripts Disponíveis

### `npm start`
Executa o aplicativo em modo de desenvolvimento.
- A página recarrega automaticamente quando você faz alterações
- Erros de lint aparecem no console

### `npm test`
Inicia o executor de testes em modo interativo.

### `npm run build`
Constrói o aplicativo para produção na pasta `build`.
- Otimiza o build para melhor performance
- Arquivos são minificados e incluem hashes nos nomes
- Aplicativo está pronto para deploy!

### `npm run eject`
⚠️ **Atenção: Esta é uma operação irreversível!**

Remove a dependência de build única do projeto e copia todas as configurações para que você tenha controle total sobre elas.

## 🎯 Como Jogar

1. **Início**: O jogador X sempre começa
2. **Jogada**: Clique em qualquer quadrado vazio para fazer sua jogada
3. **Alternância**: Os jogadores se alternam automaticamente
4. **Vitória**: O jogo detecta automaticamente quando há um vencedor
5. **Histórico**: Use os botões do histórico para voltar a jogadas anteriores
6. **Reiniciar**: Clique em "Ir para o início do jogo" para recomeçar

## 🏗️ Estrutura do Projeto

```
src/
├── App.js          # Componente principal com toda a lógica do jogo
├── App.css         # Estilos do jogo
├── index.js        # Ponto de entrada da aplicação
└── index.css       # Estilos globais
```

### Componentes Principais

- **`Square`**: Representa cada quadrado individual do tabuleiro
- **`Board`**: Gerencia o tabuleiro completo (3x3)
- **`Game`**: Componente principal que controla o estado do jogo e histórico
- **`calculateWinner`**: Função utilitária para detectar vencedores

## 🎨 Tecnologias Utilizadas

- **React** - Biblioteca JavaScript para interfaces
- **CSS3** - Estilização moderna com Flexbox
- **Create React App** - Configuração e build tools

## 📚 Recursos Adicionais

Para aprender mais sobre as tecnologias utilizadas:

- [Documentação do React](https://reactjs.org/)
- [Documentação do Create React App](https://facebook.github.io/create-react-app/docs/getting-started)
- [Tutorial Oficial do React - Jogo da Velha](https://reactjs.org/tutorial/tutorial.html)

## 🤝 Contribuindo

Sinta-se à vontade para contribuir com melhorias:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

**Desenvolvido com ❤️ usando React**
