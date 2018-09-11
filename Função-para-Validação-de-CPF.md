# Validação de CPF e CNPJ

Para validar CPF usando o Javascript pode-se utilizar o código abaixo como segue,

`function ValidCPF(strCPF) {		
		var Soma;
	    var Resto;
	    Soma = 0;
	  if (strCPF == "00000000000") return false;
	     
	  for (i=1; i<=9; i++) Soma = Soma + parseInt(strCPF.substring(i-1, i)) * (11 - i);
	  Resto = (Soma * 10) % 11;
	   
	    if ((Resto == 10) || (Resto == 11))  Resto = 0;
	    if (Resto != parseInt(strCPF.substring(9, 10)) ) return false;
	   
	  Soma = 0;
	    for (i = 1; i <= 10; i++) Soma = Soma + parseInt(strCPF.substring(i-1, i)) * (12 - i);
	    Resto = (Soma * 10) % 11;
	   
	    if ((Resto == 10) || (Resto == 11))  Resto = 0;
	    if (Resto != parseInt(strCPF.substring(10, 11) ) ) return false;
	    return true; 	    
	}	
	</script>` 

Para retornar o resultado pode-se utilizar a seguinte função,

function execValidCPF() {
    	var strCPF = document.getElementById("strCPF").value;
    	if (ValidCPF(strCPF)) {
    		alert('CPF Válido!');
    	} else {
    		alert('CPF Inválido!');
    	}
    }

## Nota:

Na URL, [Funções da Receita Federal](http://www.receita.fazenda.gov.br/aplicacoes/atcta/cpf/funcoes.js)

Encontra-se a função ValidCPF() na íntegra, no entanto, a função execValidCPF() foi desenvolvida para a situação específica de validação de cpf da aplicação Transitabile no momento do registro do usuário na página register.html.

Para maiores dúvidas, favor entrar em contato através do E-mail developer2@transitabile.com.br.