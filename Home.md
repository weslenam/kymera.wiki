Trata-se de uma biblioteca para o codeigniter gestora de modelo, sim, não requer criar modelo para cada tabela, o Kymera usa a tabela do banco. 

Atenção com o suporte a chaining e retorno de json.

Usa diretamente o active record do codeigniter então para aqueles que querem escrever where, basta seguir o padrão do próprio framework, o mesmo se aplica para join.

Futuramente quero implementar validação de formulário sendo que opção de gravar em banco de dados a validação para antes de um update ou insert validar, passível de configuração e chaining. 

Aqui já tem um banco de dados de teste (sql de criação) autoload mas pode ser instanciado normal ainda com os parâmetros de configuração.