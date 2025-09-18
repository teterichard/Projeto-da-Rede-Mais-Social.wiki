Welcome to the Projeto-da-Rede-Mais-Social wiki!

O projeto Rede Mais Social tem como finalidade criar uma plataforma que facilite a conexão entre voluntários e ONGs, desde o cadastro até a afiliação de ambos. A ideia é tornar mais simples a aproximação de pessoas dispostas a colaborar em causas sociais com organizações que precisam desse apoio. Para isso, o planejamos o sistema, seguindo o Documento de "Especificação dos cenários de Uso a serem desenvolvidos" de forma a estruturar todo o fluxo de solicitação de afiliação, validação de dados e aprovação por parte da própria Rede Mais Social.

O processo começa com a solicitação de afiliação. No caso dos voluntários, eles podem ser tanto pessoas físicas quanto pessoas jurídicas. O candidato informa seus dados iniciais, como e-mail e CPF ou CNPJ, e em seguida o sistema apresenta formulários para coleta de informações pessoais, endereço, profissão, habilidades e interesses. Esses dados são importantes porque permitem que a plataforma compreenda melhor o perfil do voluntário e consiga indicar oportunidades de participação em campanhas e atividades/ONGs. Ao final, o voluntário deve aceitar um termo de compromisso, no qual confirma que está de acordo com as regras da Rede Mais Social. Essa etapa é essencial para assegurar que todos os participantes compreendam suas responsabilidades.

Uma vez preenchido e submetido o formulário, o sistema envia um e-mail de validação, que deve ser confirmado em até 24 horas. Só depois dessa etapa o pedido segue para análise da equipe da Rede Mais Social. Também existem regras mais específicas que ajudam a reforçar a credibilidade da plataforma, como por exemplo, voluntários pessoas físicas não podem ter antecedentes criminais, enquanto voluntários pessoas jurídicas precisam apresentar certidões negativas de probidade administrativa. Da mesma forma, as ONGs devem entregar documentações que comprovem sua regularidade. 

A segunda parte do processo é a aprovação. Nessa etapa, representantes da Rede Mais Social acessam o sistema para verificar as solicitações pendentes. Eles podem analisar as informações detalhadas de cada candidato e decidir pela aprovação ou reprovação. Em caso de reprovação, o deverá ter uma justificativa do motivo. Já em caso de aprovação, o sistema gera um login e uma senha para que o voluntário possa acessar a plataforma e começar a interagir. Além disso, o sistema utiliza os dados de perfil, habilidades e interesses para sugerir ONGs e campanhas que mais se alinhem ao voluntário.

Ademais, o projeto também possui alguns requisitos não funcionais, como o processo de solicitação de afiliação, que deve ser simples e rápido, levando em média menos de sete minutos para ser concluído. Já a aprovação, feita pelos representantes da Rede Mais Social, deve ser possível em menos de quinze minutos. O sistema também deve ser ágil em termos de desempenho, garantindo que consultas e armazenamentos de informações ocorram em poucos segundos.

A seguir está a lista de classes candidatas para cada cenário, que ajudou no entendimento e desenvolvimento das [telas/protótipo](https://www.figma.com/design/kBt6shIooyovAo2LSgMpM0/Work?node-id=0-1&t=xIehn6rEvbsqs997-1) e o diagrama de classes do Dominio [diagrama de classes do Dominio](https://www.figma.com/board/4qwtVDm4hHh7jz6ZtiJx0L/Fluxo-VivoBadges-y-otras-cositas-m%C3%A1s?node-id=0-1&t=l7brBI898pUVwAuK-1) para os cenários do sistema do Rede Mais Social, que você pode conferir aqui na wiki também!


-Classe Candidato

 Atributos:

  * idCandidato
  * nome
  * email
  * cpfCnpj
  * dataNascimento
  * endereco
  * statusAfiliação (aguardando validação, aguardando aprovação, aprovado, rejeitado, bloqueado)
  * habilidades
  * interesses
  * profissão
 Métodos:

  * solicitarAfiliação()
  * validarEmail()
  * aceitarTermoCompromisso()

- Classe Voluntário (Extensão de Candidato)

 Atributos:
  * ONGs e campanhas vinculadas

 Métodos:

  * atualizarPerfil()
  * vincularONG(ong: ONG)

- Classe Aprovador, representante da R+S

 Atributos:
  * idONG
  * nome
  * email
  * senha
* Métodos:
  * aprovarAfiliação(candidato: Candidato)
  * rejeitarAfiliação(candidato: Candidato, motivo: String)
  * recomendarONG(voluntario: Voluntario)

- Classe ONG

* Atributos:

  * idONG
  * nome
  * cnpj
  * endereço
  * areaAtuacao
  * capacidade

 Métodos:

  * cadastrarONG()



 Relacionamentos
   Candidato → Voluntário: Herança pois Voluntário herda de Candidato
   Aprovador → Candidato: Associação, uma vez que o aprovador aprova ou rejeita candidatos
   Voluntário ↔ ONG: Associação, sendo que um voluntário pode se vincular a uma ou várias ONGs e uma ONG pode ter vários voluntários

