# Display Grid

    Vamos fazer um aprendizado pratico sobre
    Display Grid para poder harmonizar nossos sites. 

## Display Grid

    Colocamos ele no Elemnto Pai
    Nele definimos quantas linhas vão ter
    e quantas colunas vamos ter. 
    Grid-Template-Rows ou Column. 

### Posicionamento

    Para definirmos o posicionamento
    utilizamos comandos nos elementos filhos, 
    ali definimos onde começa e termina o que queremos. 
    Atraves do Grid-Column ou Grid-Row
    e a informação vai Onde começa (1) / Onde termina (3) 
    Mas lembre que inicia na linha de corte inicial da tela e vai até a final  para contagem.

### Grid-Templete-Areas

    Usamos para divir a tela conforme nome da propriedade.
    Lembre de colocar entre "..." e espaço vazio é .

    Mas lembre que o Grid não sabe quem é quem 
    temos que denominar os elementos filhos com seus nomes
    usando a propriedade Grid-Area.

    E podemos delimitar o tamanho atraves das propriedades que
    vimos antes através do elemento pai.


## Pratica Fazendo Calculadora.

    Não tem segredo, fizemos toda a estrutura HTML
    no Css definimos o DIV Pai como Display: Grid;
    nele definimos quantas colunas e linhas vão ter nesse display
    no caso columns: repeat (4, 1fr); e rows: repeat (7,1fr);
    depois definimos nos elementos filhos que queremos suas posições
    através do grid-row ou column com 1 (onde inicia) / 3 (onde termina)
    lembre essa contagem é apartir das linhas "imaginarias" que fazem a divisão
    das colunas ou das linhas. 

### Uso de JS.
    
    Podemos ver tambem o uso de Functions pra poder fazer 
    a calculadora funcionar, na verdade é mais facil do que eu pensava
    O ponto é saber como vincular as coisas e o que voce deseja de fato fazer
    basicamente voce vai chamar as funções, atribuir valores e mostrar como ele se comporta 
    informando quais caracteres vai ser exibidos, depois o seu valor e onde ele vai aparecer
    Parece um Bicho de Sete Cabeças, eu sei
    Mas respira... com a pratica a memorização do que cada informação faz... vai ficar mais facil