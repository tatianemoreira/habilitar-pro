<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Habilitar Infantil | Gestão da clínica</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{
  --bordo:#7B2D3B;--bordo2:#A8646E;--rosa:#F4E8E9;
  --musgo:#4E6650;--musgo2:#7E937C;--verdeclaro:#E7EDE5;
  --bg:#F4F2EF;--surface:#fff;--ink:#2F2A2C;--muted:#77706F;--line:#E7E1DE;
  --ok:#3F7A57;--okbg:#E5F1E9;--warn:#A86A1F;--warnbg:#FBF0E1;--bad:#B03A48;--badbg:#FBE9EB;
  --shadow:0 8px 26px rgba(60,40,45,.06)
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);font-family:Montserrat,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink)}
button,input,select,textarea{font:inherit}button{cursor:pointer}
.hidden{display:none!important}
/* Telas de entrada */
.gate{min-height:100vh;display:grid;place-items:center;padding:22px;background:radial-gradient(circle at 12% 8%,#efe2e3,transparent 38%),radial-gradient(circle at 92% 95%,#e3eadf,transparent 40%),var(--bg)}
.gatecard{width:min(430px,100%);background:#fff;border:1px solid var(--line);border-radius:22px;padding:30px;box-shadow:0 18px 55px rgba(70,40,48,.10)}
.gatecard .logo{display:block;width:240px;max-width:80%;margin:0 auto 20px}
.gatecard h1{font-size:22px;letter-spacing:-.5px;margin:0 0 6px;color:var(--bordo)}
.gatecard>p{font-size:12px;color:var(--muted);line-height:1.65;margin:0 0 20px}
.gatecard .formgroup{margin-bottom:13px}.gatecard .field{font-size:13px;padding:12px}
.autherror{font-size:11px;color:var(--bad);background:var(--badbg);padding:10px;border-radius:9px;margin:10px 0;display:none;line-height:1.5}
.authlinks{display:flex;justify-content:space-between;gap:10px;margin-top:14px}
.authlinks button{border:0;background:none;color:var(--bordo);font-size:11px;font-weight:700;padding:5px 0}
.authhint{font-size:10px;color:var(--muted);line-height:1.6;margin-top:14px}
code{background:#f3eeec;border-radius:5px;padding:1px 5px;font-size:11px}
/* App */
.app{display:flex;min-height:100vh}
.sidebar{width:248px;background:#fff;border-right:1px solid var(--line);padding:22px 16px;display:flex;flex-direction:column;flex-shrink:0}
.sidebar .logo{width:190px;margin:0 auto 6px;display:block}
.who{margin:14px 6px 18px;padding:12px;border-radius:12px;background:var(--rosa)}
.who strong{display:block;font-size:12px;color:var(--bordo);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.who small{display:block;font-size:10px;color:var(--muted);margin-top:3px}
.navlabel{font-size:10px;letter-spacing:1.2px;color:#a39b99;font-weight:700;padding:6px 12px 8px}
.nav{display:grid;gap:4px}
.nav button{border:0;background:transparent;color:#6f6869;text-align:left;padding:11px 13px;border-radius:10px;display:flex;gap:11px;align-items:center;font-size:13px;font-weight:600}
.nav button svg{width:18px;height:18px;flex-shrink:0}
.nav button:hover{background:#f7f3f2}
.nav button.active{background:var(--bordo);color:#fff}
.sidebottom{margin-top:auto;padding:14px 8px 0;display:grid;gap:6px}
.sidebottom button{border:1px solid var(--line);background:#fff;border-radius:9px;padding:9px;font-size:11px;font-weight:600;color:#6f6869}
.main{flex:1;min-width:0;padding:26px 32px 46px;max-width:1500px;margin:0 auto;width:100%}
.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:22px;flex-wrap:wrap}
.eyebrow{font-size:11px;color:var(--musgo);font-weight:700;letter-spacing:.4px;margin-bottom:4px}
.topbar h1{font-size:26px;letter-spacing:-.8px;margin:0;color:var(--ink)}
.topbar h1 em{font-style:normal;color:var(--bordo)}
.topactions{display:flex;gap:9px;align-items:center;flex-wrap:wrap}
.syncpill{font-size:10px;font-weight:600;color:var(--ok);background:var(--okbg);padding:7px 11px;border-radius:20px;white-space:nowrap}
.btn{border:0;border-radius:10px;padding:10px 15px;font-weight:700;font-size:12px;display:inline-flex;align-items:center;justify-content:center;gap:7px;transition:.15s;white-space:nowrap}
.btn-primary{background:var(--bordo);color:#fff;box-shadow:0 5px 12px rgba(123,45,59,.22)}.btn-primary:hover{background:#68242f}
.btn-green{background:var(--musgo);color:#fff}.btn-green:hover{background:#41573f}
.btn-light{background:#fff;border:1px solid var(--line);color:#5d5657}.btn-light:hover{border-color:var(--bordo2)}
.btn-danger{background:var(--badbg);color:var(--bad)}
.btn-sm{padding:7px 10px;font-size:11px}
.btn:disabled{opacity:.55;cursor:default}
.page{display:none}.page.active{display:block}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin-bottom:18px}
.stats.three{grid-template-columns:repeat(3,minmax(0,1fr))}
.stats.five{grid-template-columns:repeat(5,minmax(0,1fr))}
.stat{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:17px 18px;box-shadow:var(--shadow);min-width:0}
.stathead{color:var(--muted);font-size:11px;font-weight:600}
.statvalue{font-size:24px;font-weight:800;letter-spacing:-.8px;margin:10px 0 3px;color:var(--ink);overflow-wrap:anywhere}
.statfoot{font-size:10px;color:var(--muted)}
.panel{background:#fff;border:1px solid var(--line);border-radius:16px;padding:19px;box-shadow:var(--shadow);margin-bottom:16px;min-width:0}
.panelhead{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:15px;flex-wrap:wrap}
.panelhead h2{font-size:14px;margin:0;color:var(--ink)}
.panelhead p{font-size:11px;color:var(--muted);margin:4px 0 0}
.two-col{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,1fr);gap:16px}
.tablewrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th{text-align:left;color:#9a9290;font-size:10px;font-weight:700;letter-spacing:.3px;padding:10px 9px;border-bottom:1px solid var(--line)}
td{font-size:11.5px;padding:11px 9px;border-bottom:1px solid #f1ecea;color:#4d4647;vertical-align:middle}
tr:last-child td{border-bottom:0}
td.num,th.num{text-align:right}
.person{display:flex;align-items:center;gap:9px}
.avatar{width:30px;height:30px;border-radius:10px;background:var(--rosa);color:var(--bordo);display:grid;place-items:center;font-size:10px;font-weight:800;flex-shrink:0}
.person strong{display:block;color:var(--ink);font-size:11.5px}
.person small{display:block;color:var(--muted);font-size:10px;margin-top:2px}
.tag{display:inline-flex;align-items:center;gap:5px;padding:4px 9px;border-radius:20px;font-size:10px;font-weight:700;background:#f3eeec;color:#5d5657}
.tag i{width:8px;height:8px;border-radius:50%;display:inline-block}
.status{display:inline-block;padding:5px 9px;border-radius:20px;font-size:10px;font-weight:700}
.s-realizado,.s-pago{background:var(--okbg);color:var(--ok)}
.s-agendado,.s-confirmado,.s-pendente{background:var(--warnbg);color:var(--warn)}
.s-confirmado{background:var(--verdeclaro);color:var(--musgo)}
.s-cancelado,.s-faltou{background:var(--badbg);color:var(--bad)}
select.inline{padding:5px 8px;font-size:10.5px;border-radius:8px;font-weight:600}
.empty{text-align:center;padding:28px;color:var(--muted);font-size:12px}
.money{font-weight:700;color:var(--ink)}
/* Abas de especialidade */
.tabs{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:16px}
.tabs button{border:1px solid var(--line);background:#fff;border-radius:22px;padding:9px 15px;font-size:12px;font-weight:600;color:#5d5657;display:inline-flex;align-items:center;gap:7px}
.tabs button i{width:9px;height:9px;border-radius:50%}
.tabs button.on{background:var(--ink);border-color:var(--ink);color:#fff}
.tabs button .count{font-size:10px;opacity:.75}
/* Formulários */
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px;flex-wrap:wrap}
.filters{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.field,select,textarea{border:1px solid #e3dcd9;border-radius:9px;background:#fff;padding:10px 11px;color:var(--ink);font-size:12px;outline:none}
.field:focus,select:focus,textarea:focus{border-color:var(--bordo2);box-shadow:0 0 0 3px rgba(168,100,110,.15)}
.field[readonly]{background:#f8f5f4;color:#6f6869}
.search{min-width:230px}
.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
.formgroup{display:grid;gap:6px}.formgroup.full{grid-column:1/-1}
.formgroup label{font-size:10.5px;color:#6a6264;font-weight:700}
.formgroup input,.formgroup select,.formgroup textarea{width:100%}
.hint{font-size:10px;color:var(--muted);line-height:1.5}
.notice{background:var(--verdeclaro);border:1px solid #d6e0d3;color:#3f5741;border-radius:11px;padding:12px 14px;font-size:11px;line-height:1.6}
.notice.rose{background:var(--rosa);border-color:#ecd6d8;color:#6d2a35}
.modalback{position:fixed;inset:0;background:rgba(40,28,31,.45);display:none;align-items:center;justify-content:center;padding:18px;z-index:20}
.modalback.open{display:flex}
.modal{width:min(600px,100%);background:#fff;border-radius:18px;padding:22px;box-shadow:0 25px 80px rgba(40,20,25,.3);max-height:90vh;overflow:auto}
.modalhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}
.modalhead h3{margin:0;font-size:17px;color:var(--bordo)}
.close{border:0;background:#f4efee;border-radius:8px;width:32px;height:32px;color:#6a6264;font-size:18px}
.modalactions{display:flex;justify-content:flex-end;gap:8px;margin-top:18px}
/* Calendário */
.calendarhead{display:flex;align-items:center;gap:8px}
.calendarhead strong{font-size:14px;min-width:150px;text-align:center}
.calendargrid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:6px}
.dayname{text-align:center;color:#9a9290;font-size:10px;font-weight:700;padding:6px}
.daycell{min-height:92px;border:1px solid var(--line);border-radius:11px;padding:7px;background:#fff;cursor:pointer;min-width:0;text-align:left;font:inherit;color:inherit}
.daycell:hover{border-color:var(--bordo2)}
.daycell.muted{background:#faf8f7;color:#b9b1af}
.daycell.today{border-color:var(--musgo);background:#f5f8f4}
.daycell.sel{outline:2px solid var(--bordo);outline-offset:-1px}
.daynum{font-size:11px;font-weight:700}
.dayevent{display:flex;align-items:center;gap:4px;font-size:9.5px;margin-top:4px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;color:#4d4647}
.dayevent i{width:6px;height:6px;border-radius:50%;flex-shrink:0}
.more{font-size:9px;color:var(--muted);margin-top:3px}
/* Barras */
.barlist{display:grid;gap:13px}
.barrow{display:grid;grid-template-columns:130px 1fr 110px;gap:10px;align-items:center;font-size:11px;color:#5d5657}
.bartrack{height:8px;background:#f1ecea;border-radius:10px;overflow:hidden}
.barfill{height:100%;border-radius:10px}
.quicklist{display:grid;gap:11px}
.quickitem{display:flex;align-items:center;gap:10px}
.timebox{background:var(--rosa);color:var(--bordo);border-radius:9px;padding:8px 9px;font-size:10.5px;font-weight:800;min-width:52px;text-align:center}
.quickitem strong{display:block;font-size:11.5px}
.quickitem small{color:var(--muted);font-size:10px}
.bdaylist{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:9px}
.bdayitem{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:12px;padding:10px 11px}
.bdayitem.is-today{border-color:var(--bordo);background:var(--rosa)}
.bdayinfo{flex:1;min-width:0}
.bdayinfo strong{display:block;font-size:11.5px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.bdayinfo small{display:block;font-size:10px;color:var(--muted);margin-top:2px}
.bdaywhen{font-size:9.5px;font-weight:800;color:var(--musgo);background:var(--verdeclaro);border-radius:20px;padding:4px 8px;white-space:nowrap}
.wa{font-size:10px;font-weight:700;color:var(--ok);text-decoration:none}
.toast{position:fixed;bottom:22px;right:22px;background:#2f2a2c;color:#fff;padding:12px 17px;border-radius:10px;font-size:12px;box-shadow:var(--shadow);opacity:0;transform:translateY(10px);transition:.2s;z-index:50;pointer-events:none;max-width:min(380px,90vw)}
.toast.show{opacity:1;transform:translateY(0)}
@media(max-width:1100px){.stats.five{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:950px){.sidebar{width:210px}.main{padding:22px 18px}.stats{grid-template-columns:repeat(2,minmax(0,1fr))}.two-col{grid-template-columns:minmax(0,1fr)}}
@media(max-width:700px){
  html,body{overflow-x:hidden}
  .app{display:block}
  .sidebar{width:100%;padding:12px;border-right:0;border-bottom:1px solid var(--line)}
  .sidebar .logo{width:130px;margin:0 0 4px}
  .who{margin:8px 0 10px;padding:9px 11px}
  .navlabel,.sidebottom{display:none}
  .nav{display:flex;overflow-x:auto;gap:5px}
  .nav button{flex:0 0 auto;white-space:nowrap;padding:9px 11px;font-size:12px}
  .main{padding:16px 12px 34px}
  .topbar h1{font-size:21px}
  .topactions{width:100%}.topactions .btn{flex:1 1 auto}
  .stats,.stats.three,.stats.five{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
  .stat{padding:12px}.statvalue{font-size:19px}
  .formgrid{grid-template-columns:minmax(0,1fr)}.formgroup.full{grid-column:1}
  .panel{padding:13px}
  .tablewrap table{min-width:640px}
  .toolbar{flex-direction:column;align-items:stretch}
  .filters{display:grid;grid-template-columns:minmax(0,1fr)}
  .search{min-width:0;width:100%}
  .panel:has(.calendargrid){overflow-x:auto}
  .calendargrid{min-width:560px}
  .barrow{grid-template-columns:90px 1fr 90px}
  .modalback{align-items:flex-end;padding:0}
  .modal{width:100%;max-height:92vh;border-radius:18px 18px 0 0}
  .sidebottom-mobile{display:flex!important}
}
.sidebottom-mobile{display:none;gap:6px;margin-top:8px}
.sidebottom-mobile button{flex:1;border:1px solid var(--line);background:#fff;border-radius:9px;padding:8px;font-size:11px;font-weight:600;color:#6f6869}
</style>
</head>
<body>

<!-- Configuração pendente -->
<div class="gate hidden" id="setupScreen">
  <div class="gatecard">
    <img class="logo" src="" data-logo alt="Habilitar Infantil">
    <h1>Falta conectar ao banco</h1>
    <p>Abra este arquivo num editor de texto e preencha <code>SUPABASE_URL</code> e <code>SUPABASE_KEY</code> no início do bloco de script, com os dados do projeto Supabase da clínica. Depois rode o arquivo SQL que acompanha este sistema.</p>
  </div>
</div>

<!-- Login -->
<div class="gate hidden" id="authScreen">
  <div class="gatecard">
    <img class="logo" src="" data-logo alt="Habilitar Infantil">
    <h1 id="authTitle">Acesse sua conta</h1>
    <p id="authSubtitle">Entre com o e-mail liberado pela clínica.</p>
    <form id="authForm">
      <div class="formgroup"><label for="authEmail">E-mail</label><input class="field" id="authEmail" type="email" required autocomplete="email" placeholder="voce@email.com"></div>
      <div class="formgroup" id="passwordGroup"><label for="authPassword">Senha</label><input class="field" id="authPassword" type="password" required minlength="6" autocomplete="current-password" placeholder="Mínimo de 6 caracteres"></div>
      <div class="autherror" id="authError"></div>
      <button class="btn btn-primary" id="authSubmit" type="submit" style="width:100%;padding:13px">Entrar</button>
    </form>
    <div class="authlinks"><button type="button" id="authToggle">Primeiro acesso? Criar senha</button><button type="button" id="forgotButton">Esqueci minha senha</button></div>
    <div class="authhint">Só entram os e-mails cadastrados pelas sócias em Equipe. No primeiro acesso, use "Criar senha" com o mesmo e-mail.</div>
  </div>
</div>

<!-- Sem permissão -->
<div class="gate hidden" id="blockedScreen">
  <div class="gatecard">
    <img class="logo" src="" data-logo alt="Habilitar Infantil">
    <h1>Acesso ainda não liberado</h1>
    <p>O e-mail <strong id="blockedEmail"></strong> não está na equipe da clínica ou foi desativado. Peça a uma das sócias para cadastrá-lo em Equipe e entre de novo.</p>
    <button class="btn btn-light" style="width:100%" onclick="logout()">Sair e trocar de e-mail</button>
  </div>
</div>

<!-- Aplicativo -->
<div class="app hidden" id="mainApp">
<aside class="sidebar">
  <img class="logo" src="" data-logo alt="Habilitar Infantil">
  <div class="who"><strong id="whoName"></strong><small id="whoRole"></small></div>
  <div class="navlabel">MENU</div>
  <nav class="nav" id="nav"></nav>
  <div class="sidebottom"><button onclick="reloadData(true)">Atualizar dados</button><button onclick="logout()">Sair</button></div>
  <div class="sidebottom-mobile"><button onclick="reloadData(true)">Atualizar</button><button onclick="logout()">Sair</button></div>
</aside>
<main class="main">
  <header class="topbar">
    <div><div class="eyebrow" id="greeting"></div><h1 id="pageTitle">Agenda</h1></div>
    <div class="topactions"><span class="syncpill" id="syncStatus">● Conectado</span><button class="btn btn-primary" id="topNew" onclick="openAtendimento()">＋ Novo atendimento</button></div>
  </header>

  <!-- Visão geral (sócias) -->
  <section class="page" id="page-visao">
    <div class="stats">
      <div class="stat"><div class="stathead">Atendimentos hoje</div><div class="statvalue" id="kHoje">0</div><div class="statfoot">Sem contar cancelados</div></div>
      <div class="stat"><div class="stathead">Atendimentos no mês</div><div class="statvalue" id="kMes">0</div><div class="statfoot" id="kMesFoot">—</div></div>
      <div class="stat"><div class="stathead">Produção do mês</div><div class="statvalue" id="kProd">R$ 0</div><div class="statfoot">Sessões realizadas</div></div>
      <div class="stat"><div class="stathead">A receber</div><div class="statvalue" id="kPend">R$ 0</div><div class="statfoot">Realizadas e não pagas</div></div>
    </div>
    <div class="two-col">
      <div class="panel"><div class="panelhead"><div><h2>Mês por especialidade</h2><p>Atendimentos agendados e realizados no mês atual</p></div></div><div class="barlist" id="visaoEspec"></div></div>
      <div class="panel"><div class="panelhead"><div><h2>Hoje na clínica</h2><p>Próximos horários de todas as especialidades</p></div><button class="btn btn-light btn-sm" onclick="showPage('agenda')">Abrir agenda</button></div><div id="visaoHoje"></div></div>
    </div>
    <div class="panel"><div class="panelhead"><div><h2>Aniversariantes</h2><p>Pacientes que fazem aniversário hoje e nos próximos 30 dias</p></div></div><div id="visaoBday"></div></div>
  </section>

  <!-- Agenda -->
  <section class="page" id="page-agenda">
    <div class="tabs" id="especTabs"></div>
    <div class="panel">
      <div class="toolbar">
        <div class="calendarhead"><button class="btn btn-light btn-sm" onclick="changeMonth(-1)" aria-label="Mês anterior">‹</button><strong id="monthLabel"></strong><button class="btn btn-light btn-sm" onclick="changeMonth(1)" aria-label="Próximo mês">›</button><button class="btn btn-light btn-sm" onclick="goToday()">Hoje</button></div>
        <span class="hint">Clique num dia para ver os horários</span>
      </div>
      <div class="calendargrid" id="calendarGrid"></div>
    </div>
    <div class="panel">
      <div class="panelhead"><div><h2 id="dayTitle">Atendimentos</h2><p id="daySub">Atualize status e pagamento direto na lista</p></div></div>
      <div class="toolbar"><div class="filters">
        <input class="field search" id="agSearch" placeholder="Buscar paciente ou profissional..." oninput="renderAgendaList()">
        <input class="field" type="date" id="agDate" onchange="state.selDate=this.value;renderAgenda()">
        <select id="agStatus" onchange="renderAgendaList()"><option value="">Todos os status</option><option>Agendado</option><option>Confirmado</option><option>Realizado</option><option>Faltou</option><option>Cancelado</option></select>
        <button class="btn btn-light btn-sm" onclick="state.selDate='';document.getElementById('agDate').value='';renderAgenda()">Ver o mês todo</button>
      </div></div>
      <div class="tablewrap"><table><thead><tr id="agHead"></tr></thead><tbody id="agRows"></tbody></table></div>
    </div>
  </section>

  <!-- Pacientes -->
  <section class="page" id="page-pacientes">
    <div class="panel">
      <div class="toolbar"><input class="field search" id="pacSearch" placeholder="Buscar por nome, responsável ou telefone..." oninput="renderPacientes()"><button class="btn btn-primary" onclick="openPaciente()">＋ Novo paciente</button></div>
      <div class="tablewrap"><table><thead><tr><th>PACIENTE</th><th>RESPONSÁVEL</th><th>TELEFONE</th><th>CONVÊNIO</th><th>ESPECIALIDADES</th><th>AÇÕES</th></tr></thead><tbody id="pacRows"></tbody></table></div>
    </div>
    <div class="notice rose" id="pacNotice">Use as observações só para dados administrativos (horário preferido, quem traz a criança, autorização do convênio). Evolução clínica e prontuário não devem ficar neste sistema.</div>
  </section>

  <!-- Financeiro (sócias) -->
  <section class="page" id="page-financeiro">
    <div class="toolbar"><div class="calendarhead"><button class="btn btn-light btn-sm" onclick="finShift(-1)" aria-label="Mês anterior">‹</button><strong id="finLabel"></strong><button class="btn btn-light btn-sm" onclick="finShift(1)" aria-label="Próximo mês">›</button><button class="btn btn-light btn-sm" onclick="finToday()">Mês atual</button></div></div>
    <div class="stats five">
      <div class="stat"><div class="stathead">Previsto</div><div class="statvalue" id="fin_fPrev">R$ 0</div><div class="statfoot">Agendado no mês, sem cancelados</div></div>
      <div class="stat"><div class="stathead">Realizado</div><div class="statvalue" id="fin_fReal">R$ 0</div><div class="statfoot" id="fin_fRealFoot">—</div></div>
      <div class="stat"><div class="stathead">Recebido</div><div class="statvalue" id="fin_fRec">R$ 0</div><div class="statfoot">Marcado como pago</div></div>
      <div class="stat"><div class="stathead">A receber</div><div class="statvalue" id="fin_fPend">R$ 0</div><div class="statfoot">Realizado e não pago</div></div>
      <div class="stat"><div class="stathead">Faltas</div><div class="statvalue" id="fin_fFaltas">0</div><div class="statfoot" id="fin_fFaltasFoot">—</div></div>
    </div>
    <div class="two-col">
      <div class="panel"><div class="panelhead"><div><h2>Por especialidade</h2><p>Sessões realizadas no mês</p></div></div><div class="tablewrap"><table><thead><tr><th>ESPECIALIDADE</th><th class="num">SESSÕES</th><th class="num">FALTAS</th><th class="num">REALIZADO</th><th class="num">RECEBIDO</th></tr></thead><tbody id="fin_fEspec"></tbody></table></div></div>
      <div class="panel"><div class="panelhead"><div><h2>Por convênio</h2><p>Sessões realizadas no mês</p></div></div><div class="tablewrap"><table><thead><tr><th>CONVÊNIO</th><th class="num">SESSÕES</th><th class="num">VALOR</th></tr></thead><tbody id="fin_fConv"></tbody></table></div></div>
    </div>
    <div class="panel"><div class="panelhead"><div><h2>Por profissional</h2><p>Sessões realizadas no mês</p></div></div><div class="tablewrap"><table><thead><tr><th>PROFISSIONAL</th><th>ESPECIALIDADE</th><th class="num">SESSÕES</th><th class="num">FALTAS</th><th class="num">REALIZADO</th></tr></thead><tbody id="fin_fProf"></tbody></table></div></div>
    <div class="panel"><div class="panelhead"><div><h2>Pagamentos pendentes</h2><p>Sessões realizadas no mês que ainda não foram pagas</p></div></div><div class="tablewrap"><table><thead><tr><th>DATA</th><th>PACIENTE</th><th>ESPECIALIDADE</th><th>CONVÊNIO</th><th class="num">VALOR</th><th>AÇÃO</th></tr></thead><tbody id="fin_fPendRows"></tbody></table></div></div>
  </section>

  <!-- Convênios (sócias) -->
  <section class="page" id="page-convenios">
    <div class="panel">
      <div class="panelhead"><div><h2>Valor por sessão de cada convênio</h2><p>O valor entra automaticamente no atendimento quando o convênio é escolhido</p></div><button class="btn btn-primary" onclick="openConvenio()">＋ Novo convênio</button></div>
      <div class="tablewrap"><table><thead><tr><th>CONVÊNIO</th><th class="num">VALOR POR SESSÃO</th><th class="num">PACIENTES</th><th>SITUAÇÃO</th><th>AÇÕES</th></tr></thead><tbody id="convRows"></tbody></table></div>
    </div>
    <div class="notice">Mudar o valor de um convênio vale para os próximos atendimentos. Os já lançados guardam o valor da época, para o financeiro dos meses passados não mudar.</div>
  </section>

  <!-- Equipe (sócias) -->
  <section class="page" id="page-equipe">
    <div class="panel">
      <div class="panelhead"><div><h2>Quem acessa o sistema</h2><p>Cada e-mail entra só no que o papel permite</p></div><button class="btn btn-primary" onclick="openMembro()">＋ Novo acesso</button></div>
      <div class="tablewrap"><table><thead><tr><th>NOME</th><th>E-MAIL</th><th>PAPEL</th><th>ESPECIALIDADE</th><th>SITUAÇÃO</th><th>AÇÕES</th></tr></thead><tbody id="equipeRows"></tbody></table></div>
    </div>
    <div class="notice"><strong>Sócia</strong>: vê e edita tudo, inclusive financeiro, convênios e equipe. <strong>Secretaria</strong>: todas as agendas e todos os pacientes, sem financeiro. <strong>Profissional</strong>: só a agenda e os pacientes da própria especialidade. Depois de cadastrar, a pessoa entra em "Primeiro acesso? Criar senha" com o mesmo e-mail.</div>
  </section>
</main>
</div>

<div class="modalback" id="modalBack"><div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle"><div class="modalhead"><h3 id="modalTitle">Novo registro</h3><button class="close" onclick="closeModal()" aria-label="Fechar">×</button></div><div id="modalBody"></div></div></div>
<div class="toast" id="toast" role="status"></div>

<script>
const LOGO='data:image/webp;base64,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';
document.querySelectorAll('img[data-logo]').forEach(i=>i.src=LOGO);

/* ===== Configuração: dados do projeto Supabase da clínica ===== */
const SUPABASE_URL='https://jvoolccemtykntklxpbx.supabase.co';      // ex.: https://xxxxx.supabase.co
const SUPABASE_KEY='sb_publishable_mZPxyYciFljL0wNhlnAK1A_zERSNNdM';       // Project Settings › API › publishable/anon key

const configured=!SUPABASE_URL.startsWith('COLE')&&!SUPABASE_KEY.startsWith('COLE');
const sb=configured&&window.supabase?.createClient?window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY,{auth:{autoRefreshToken:true,persistSession:true,detectSessionInUrl:true}}):null;

const ESPEC={
  fisio:{nome:'Fisioterapia',curto:'Fisio',cor:'#4E6650'},
  to:{nome:'Terapia Ocupacional',curto:'TO',cor:'#A8646E'},
  fono:{nome:'Fonoaudiologia',curto:'Fono',cor:'#7B2D3B'},
  nutri:{nome:'Nutrição',curto:'Nutri',cor:'#7D8547'},
  psico:{nome:'Psicologia',curto:'Psico',cor:'#6C5B7B'}
};
const PAPEL={socia:'Sócia',secretaria:'Secretaria',profissional:'Profissional'};
const STATUS=['Agendado','Confirmado','Realizado','Faltou','Cancelado'];
const T={membros:'clin_membros',convenios:'clin_convenios',pacientes:'clin_pacientes',atendimentos:'clin_atendimentos'};
const ICON={
  visao:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="7" height="9" rx="1.5"/><rect x="14" y="3" width="7" height="5" rx="1.5"/><rect x="14" y="12" width="7" height="9" rx="1.5"/><rect x="3" y="16" width="7" height="5" rx="1.5"/></svg>',
  agenda:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="18" height="17" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>',
  pacientes:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="9" cy="8" r="3.5"/><path d="M2.5 20c.8-3.5 3.4-5.5 6.5-5.5s5.7 2 6.5 5.5"/><circle cx="17.5" cy="9.5" r="2.5"/><path d="M17 14.6c2.3.2 4 1.8 4.5 4.4"/></svg>',
  financeiro:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 20h18"/><rect x="5" y="11" width="3" height="6"/><rect x="10.5" y="7" width="3" height="10"/><rect x="16" y="4" width="3" height="13"/></svg>',
  convenios:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="5" width="19" height="14" rx="2"/><path d="M2.5 10h19M6.5 15h4"/></svg>',
  equipe:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3l7 3v5c0 4.5-3 8.3-7 10-4-1.7-7-5.5-7-10V6z"/><path d="M9 12l2 2 4-4"/></svg>'
};

let user=null,me=null,authMode='login';
let db={membros:[],convenios:[],pacientes:[],atendimentos:[]};
const state={page:'agenda',espec:'todas',cal:new Date(),selDate:'',fin:''};

/* ===== Utilidades ===== */
const pad=n=>String(n).padStart(2,'0');
const isoOf=d=>`${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const todayISO=()=>isoOf(new Date());
const money=v=>Number(v||0).toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const dateBR=s=>s?new Date(s+'T12:00:00').toLocaleDateString('pt-BR'):'—';
const hhmm=t=>String(t||'').slice(0,5);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>crypto.randomUUID?crypto.randomUUID():'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g,c=>{const r=Math.random()*16|0;return(c==='x'?r:(r&3|8)).toString(16)});
const initials=n=>String(n||'?').trim().split(/\s+/).slice(0,2).map(x=>x[0]).join('').toUpperCase();
const statusClass=s=>'s-'+String(s).toLowerCase();
function monthLabel(ym){const [y,m]=ym.split('-').map(Number);const t=new Date(y,m-1,1).toLocaleDateString('pt-BR',{month:'long',year:'numeric'});return t[0].toUpperCase()+t.slice(1)}
function addMonths(ym,n){const [y,m]=ym.split('-').map(Number);const d=new Date(y,m-1+n,1);return `${d.getFullYear()}-${pad(d.getMonth()+1)}`}
function addDays(iso,n){const d=new Date(iso+'T12:00:00');d.setDate(d.getDate()+n);return isoOf(d)}
function idade(nasc){if(!nasc)return '';const [by,bm,bd]=nasc.split('-').map(Number),n=new Date();let a=n.getFullYear()-by;if(n.getMonth()+1<bm||(n.getMonth()+1===bm&&n.getDate()<bd))a--;if(a<1){let m=(n.getFullYear()-by)*12+(n.getMonth()+1-bm);if(n.getDate()<bd)m--;return Math.max(m,0)+(m===1?' mês':' meses')}return a+(a===1?' ano':' anos')}
function toast(msg){const t=document.getElementById('toast');t.textContent=msg;t.classList.add('show');clearTimeout(toast._t);toast._t=setTimeout(()=>t.classList.remove('show'),2800)}
function setSync(msg,err){const el=document.getElementById('syncStatus');el.textContent='● '+msg;el.style.color=err?'var(--bad)':'var(--ok)';el.style.background=err?'var(--badbg)':'var(--okbg)'}

/* Papéis */
const isSocia=()=>me?.papel==='socia';
const isSec=()=>me?.papel==='secretaria';
const isProf=()=>me?.papel==='profissional';
const veTudo=()=>isSocia()||isSec();
const especsVisiveis=()=>isProf()?[me.especialidade]:Object.keys(ESPEC);

/* Consultas locais */
const pacienteDe=id=>db.pacientes.find(p=>p.id===id);
const nomePaciente=id=>pacienteDe(id)?.nome||'Paciente sem acesso';
const convenioDe=id=>db.convenios.find(c=>c.id===id);
const nomeConvenio=id=>convenioDe(id)?.nome||'—';
const membroDe=email=>db.membros.find(m=>m.email===email);
const nomeMembro=email=>email?(membroDe(email)?.nome||email.split('@')[0]):'—';
const profissionaisDe=esp=>db.membros.filter(m=>m.papel==='profissional'&&m.ativo&&m.especialidade===esp).sort((a,b)=>a.nome.localeCompare(b.nome));
const atVisiveis=()=>db.atendimentos.filter(a=>especsVisiveis().includes(a.especialidade));
const atDaAba=()=>atVisiveis().filter(a=>state.espec==='todas'||a.especialidade===state.espec);
const tagEspec=k=>`<span class="tag"><i style="background:${ESPEC[k]?.cor||'#999'}"></i>${esc(ESPEC[k]?.curto||k)}</span>`;

/* ===== Banco ===== */
async function q(promise){const {data,error}=await promise;if(error)throw error;return data}
async function reloadData(showToast){
  if(!sb||!me)return;
  setSync('Atualizando...');
  try{
    const [m,c,p,a]=await Promise.all([
      q(sb.from(T.membros).select('*').order('nome')),
      q(sb.from(T.convenios).select('*').order('nome')),
      q(sb.from(T.pacientes).select('*').order('nome')),
      q(sb.from(T.atendimentos).select('*').order('data').order('hora'))
    ]);
    db={membros:m,convenios:c,pacientes:p,atendimentos:a};
    setSync('Atualizado '+new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'}));
    renderAll();
    if(showToast)toast('Dados atualizados.');
  }catch(e){console.error(e);setSync('Falha ao carregar',true);alert('Não foi possível carregar os dados: '+friendly(e))}
}
function friendly(e){const m=e?.message||String(e);if(/row-level security|violates row-level/i.test(m))return 'seu acesso não permite esta ação. (Detalhe: '+m+')';if(/permission denied/i.test(m))return 'o banco ainda não liberou as tabelas para o sistema. Rode o arquivo clinica_permissoes.sql no Supabase. (Detalhe: '+m+')';if(/does not exist|could not find the table/i.test(m))return 'as tabelas ainda não foram criadas. Rode o arquivo SQL no Supabase.';if(/foreign key|violates foreign key/i.test(m))return 'este registro está ligado a outros e não pode ser removido.';if(/duplicate key/i.test(m))return 'já existe um registro com esse nome ou e-mail.';return m}
async function salvar(kind,row,isNew,key='id'){
  setSync('Salvando...');
  try{
    let saved;
    if(isNew)saved=await q(sb.from(T[kind]).insert(row).select().single());
    else{const {[key]:k,...rest}=row;saved=await q(sb.from(T[kind]).update(rest).eq(key,k).select().single())}
    const i=db[kind].findIndex(x=>x[key]===saved[key]);if(i>=0)db[kind][i]=saved;else db[kind].push(saved);
    setSync('Salvo');renderAll();return saved;
  }catch(e){console.error(e);setSync('Erro ao salvar',true);alert('Não foi possível salvar: '+friendly(e));throw e}
}
async function excluir(kind,id,key='id'){
  setSync('Excluindo...');
  try{await q(sb.from(T[kind]).delete().eq(key,id).select());db[kind]=db[kind].filter(x=>x[key]!==id);setSync('Salvo');renderAll();return true}
  catch(e){console.error(e);setSync('Erro',true);alert('Não foi possível excluir: '+friendly(e));return false}
}

/* ===== Entrada ===== */
function show(id){['setupScreen','authScreen','blockedScreen','mainApp'].forEach(s=>document.getElementById(s).classList.toggle('hidden',s!==id))}
function authError(msg){const el=document.getElementById('authError');el.textContent=msg;el.style.display=msg?'block':'none'}
async function init(){
  if(!configured){show('setupScreen');return}
  if(!sb){show('authScreen');authError('Não foi possível carregar a conexão. Verifique a internet e abra o sistema por um endereço http/https.');return}
  try{const {data:{session}}=await sb.auth.getSession();if(session)await enter(session.user);else show('authScreen')}
  catch(e){console.error(e);show('authScreen');authError('Não foi possível conectar ao banco. Tente de novo em instantes.')}
}
async function enter(u){
  user=u;const email=(u.email||'').toLowerCase();
  let row=null;
  try{row=await q(sb.from(T.membros).select('*').eq('email',email).maybeSingle())}catch(e){console.error(e);show('authScreen');authError('Não foi possível verificar seu acesso: '+friendly(e));return}
  if(!row||!row.ativo){document.getElementById('blockedEmail').textContent=email;show('blockedScreen');return}
  me=row;
  document.getElementById('whoName').textContent=me.nome;
  document.getElementById('whoRole').textContent=PAPEL[me.papel]+(isProf()?' · '+ESPEC[me.especialidade].nome:'');
  const h=new Date().getHours();
  document.getElementById('greeting').textContent=(h<12?'Bom dia':h<18?'Boa tarde':'Boa noite')+', '+me.nome.split(' ')[0];
  if(isProf())state.espec=me.especialidade;
  buildNav();show('mainApp');
  await reloadData();
  showPage(isSocia()?'visao':'agenda');
}
function toggleAuthMode(){
  authMode=authMode==='login'?'signup':'login';authError('');const s=authMode==='signup';
  document.getElementById('authTitle').textContent=s?'Primeiro acesso':'Acesse sua conta';
  document.getElementById('authSubtitle').textContent=s?'Use o e-mail que a clínica cadastrou e crie sua senha.':'Entre com o e-mail liberado pela clínica.';
  document.getElementById('authSubmit').textContent=s?'Criar senha':'Entrar';
  document.getElementById('authToggle').textContent=s?'Já tenho senha':'Primeiro acesso? Criar senha';
  document.getElementById('forgotButton').style.display=s?'none':'inline';
  document.getElementById('authPassword').autocomplete=s?'new-password':'current-password';
}
function showRecovery(){authMode='recovery';show('authScreen');authError('');document.getElementById('authTitle').textContent='Defina uma nova senha';document.getElementById('authSubtitle').textContent='Escolha a nova senha da sua conta.';document.querySelector('#passwordGroup label').textContent='Nova senha';document.getElementById('authSubmit').textContent='Salvar nova senha';document.getElementById('authToggle').style.display='none';document.getElementById('forgotButton').style.display='none'}
async function handleAuth(e){
  e.preventDefault();authError('');if(!sb)return;
  const email=document.getElementById('authEmail').value.trim().toLowerCase(),password=document.getElementById('authPassword').value,btn=document.getElementById('authSubmit');
  btn.disabled=true;const label=btn.textContent;btn.textContent='Aguarde...';
  try{
    let r;
    if(authMode==='recovery'){r=await sb.auth.updateUser({password});if(r.error)throw r.error;authError('Senha atualizada. Entre com a nova senha.');authMode='signup';toggleAuthMode();document.getElementById('authToggle').style.display='inline';document.querySelector('#passwordGroup label').textContent='Senha';return}
    if(authMode==='signup'){r=await sb.auth.signUp({email,password,options:{emailRedirectTo:location.href.split('#')[0]}});if(r.error)throw r.error;if(!r.data.session){authError('Senha criada. Confira seu e-mail para confirmar o cadastro e depois entre.');return}}
    else{r=await sb.auth.signInWithPassword({email,password});if(r.error)throw r.error}
    await enter(r.data.user);
  }catch(err){authError(/invalid login/i.test(err.message||'')?'E-mail ou senha incorretos.':(err.message||'Não foi possível entrar.'))}
  finally{btn.disabled=false;if(btn.textContent==='Aguarde...')btn.textContent=label}
}
async function sendRecovery(){authError('');const email=document.getElementById('authEmail').value.trim();if(!email){authError('Digite seu e-mail para receber o link.');return}const {error}=await sb.auth.resetPasswordForEmail(email,{redirectTo:location.href.split('#')[0]});authError(error?error.message:'Se o e-mail estiver cadastrado, você vai receber o link para trocar a senha.')}
async function logout(){if(sb)await sb.auth.signOut();user=null;me=null;db={membros:[],convenios:[],pacientes:[],atendimentos:[]};show('authScreen')}

/* ===== Navegação ===== */
function navItems(){
  if(isSocia())return [['visao','Visão geral'],['agenda','Agenda'],['pacientes','Pacientes'],['financeiro','Financeiro'],['convenios','Convênios'],['equipe','Equipe']];
  if(isSec())return [['agenda','Agendas'],['pacientes','Pacientes']];
  return [['agenda','Minha agenda'],['pacientes','Meus pacientes']];
}
function buildNav(){document.getElementById('nav').innerHTML=navItems().map(([k,l])=>`<button data-page="${k}" onclick="showPage('${k}')">${ICON[k]}<span>${l}</span></button>`).join('')}
function showPage(name){
  if(!navItems().some(([k])=>k===name))name=navItems()[0][0];
  state.page=name;
  document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id==='page-'+name));
  document.querySelectorAll('#nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===name));
  const titles={visao:'Visão geral',agenda:isProf()?'Agenda de <em>'+ESPEC[me.especialidade].nome+'</em>':'Agenda',pacientes:isProf()?'Meus <em>pacientes</em>':'Pacientes',financeiro:'Financeiro',convenios:'Convênios',equipe:'Equipe'};
  document.getElementById('pageTitle').innerHTML=titles[name];
  document.getElementById('topNew').classList.toggle('hidden',!['visao','agenda','pacientes'].includes(name));
  renderAll();window.scrollTo(0,0);
}
function renderAll(){
  if(!me)return;
  const p=state.page;
  if(p==='visao')renderVisao();
  if(p==='agenda')renderAgenda();
  if(p==='pacientes')renderPacientes();
  if(p==='financeiro')renderFinanceiro();
  if(p==='convenios')renderConvenios();
  if(p==='equipe')renderEquipe();
}

/* ===== Visão geral ===== */
function renderVisao(){
  const hoje=todayISO(),mes=hoje.slice(0,7),at=db.atendimentos;
  const hojeList=at.filter(a=>a.data===hoje&&a.status!=='Cancelado').sort((a,b)=>a.hora.localeCompare(b.hora));
  const mesList=at.filter(a=>a.data.startsWith(mes)&&a.status!=='Cancelado');
  const real=mesList.filter(a=>a.status==='Realizado');
  document.getElementById('kHoje').textContent=hojeList.length;
  document.getElementById('kMes').textContent=mesList.length;
  document.getElementById('kMesFoot').textContent=`${real.length} realizados até agora`;
  document.getElementById('kProd').textContent=money(real.reduce((s,a)=>s+Number(a.valor),0));
  document.getElementById('kPend').textContent=money(real.filter(a=>a.pagamento!=='Pago').reduce((s,a)=>s+Number(a.valor),0));
  const porEsp=Object.keys(ESPEC).map(k=>{const l=mesList.filter(a=>a.especialidade===k);return {k,total:l.length,real:l.filter(a=>a.status==='Realizado').length}});
  const max=Math.max(1,...porEsp.map(x=>x.total));
  document.getElementById('visaoEspec').innerHTML=porEsp.map(x=>`<div class="barrow"><span>${ESPEC[x.k].nome}</span><div class="bartrack"><div class="barfill" style="width:${x.total/max*100}%;background:${ESPEC[x.k].cor}"></div></div><strong style="text-align:right">${x.total} <small style="font-weight:500;color:var(--muted)">(${x.real} feitos)</small></strong></div>`).join('');
  const agora=new Date().toTimeString().slice(0,5);
  const prox=hojeList.filter(a=>hhmm(a.hora)>=agora&&!['Realizado','Faltou'].includes(a.status)).slice(0,6);
  document.getElementById('visaoHoje').innerHTML=prox.length?'<div class="quicklist">'+prox.map(a=>`<div class="quickitem"><div class="timebox">${hhmm(a.hora)}</div><div style="min-width:0"><strong>${esc(nomePaciente(a.paciente_id))}</strong><small>${ESPEC[a.especialidade].nome} · ${esc(nomeMembro(a.profissional_email))}</small></div></div>`).join('')+'</div>':'<div class="empty">Nenhum horário pela frente hoje.</div>';
  renderBirthdays('visaoBday');
}
function proximoAniv(nasc){const [by,bm,bd]=nasc.split('-').map(Number),n=new Date(),t0=new Date(n.getFullYear(),n.getMonth(),n.getDate());const build=y=>{const leap=(y%4===0&&y%100!==0)||y%400===0;return new Date(y,bm-1,(bm===2&&bd===29&&!leap)?28:bd)};let nb=build(t0.getFullYear());if(nb<t0)nb=build(t0.getFullYear()+1);return {date:nb,days:Math.round((nb-t0)/864e5),turning:nb.getFullYear()-by}}
function waLink(phone,txt){const d=String(phone||'').replace(/\D/g,'');if(d.length<10)return '';return `https://wa.me/${d.length<=11?'55'+d:d}?text=${encodeURIComponent(txt)}`}
function renderBirthdays(target){
  const list=db.pacientes.filter(p=>p.nascimento).map(p=>({p,...proximoAniv(p.nascimento)})).filter(x=>x.days<=30).sort((a,b)=>a.days-b.days);
  document.getElementById(target).innerHTML=list.length?'<div class="bdaylist">'+list.map(x=>{const quando=x.days===0?'Hoje':x.days===1?'Amanhã':`Em ${x.days} dias`;const link=waLink(x.p.telefone,`Olá! A equipe da Habilitar Infantil deseja um feliz aniversário para ${x.p.nome.split(' ')[0]}! Que o novo ano seja cheio de conquistas.`);return `<div class="bdayitem ${x.days===0?'is-today':''}"><div class="avatar">${initials(x.p.nome)}</div><div class="bdayinfo"><strong>${esc(x.p.nome)}</strong><small>${x.date.toLocaleDateString('pt-BR',{day:'2-digit',month:'short'})} · faz ${x.turning} ${x.turning===1?'ano':'anos'}${link?` · <a class="wa" href="${link}" target="_blank" rel="noopener">WhatsApp</a>`:''}</small></div><span class="bdaywhen">${quando}</span></div>`}).join('')+'</div>':'<div class="empty">Nenhum aniversário nos próximos 30 dias. Cadastre a data de nascimento dos pacientes para ver os avisos aqui.</div>';
}

/* ===== Agenda ===== */
function renderTabs(){
  const el=document.getElementById('especTabs');
  if(isProf()){el.innerHTML='';el.classList.add('hidden');return}
  el.classList.remove('hidden');
  const mes=`${state.cal.getFullYear()}-${pad(state.cal.getMonth()+1)}`;
  const cnt=k=>db.atendimentos.filter(a=>a.data.startsWith(mes)&&a.status!=='Cancelado'&&(k==='todas'||a.especialidade===k)).length;
  el.innerHTML=[['todas','Todas','#2F2A2C'],...Object.entries(ESPEC).map(([k,v])=>[k,v.nome,v.cor])].map(([k,l,c])=>`<button class="${state.espec===k?'on':''}" onclick="state.espec='${k}';renderAgenda()">${k==='todas'?'':`<i style="background:${c}"></i>`}${l} <span class="count">${cnt(k)}</span></button>`).join('');
}
function changeMonth(n){state.cal=new Date(state.cal.getFullYear(),state.cal.getMonth()+n,1);state.selDate='';document.getElementById('agDate').value='';renderAgenda()}
function goToday(){state.cal=new Date();state.selDate=todayISO();document.getElementById('agDate').value=state.selDate;renderAgenda()}
function pickDay(iso){state.selDate=state.selDate===iso?'':iso;document.getElementById('agDate').value=state.selDate;const d=new Date(iso+'T12:00:00');if(d.getMonth()!==state.cal.getMonth())state.cal=new Date(d.getFullYear(),d.getMonth(),1);renderAgenda()}
function renderAgenda(){
  if(!state.selDate&&!renderAgenda._init){state.selDate=todayISO();document.getElementById('agDate').value=state.selDate;renderAgenda._init=true}
  if(state.selDate){const d=new Date(state.selDate+'T12:00:00');if(d.getMonth()!==state.cal.getMonth()||d.getFullYear()!==state.cal.getFullYear())state.cal=new Date(d.getFullYear(),d.getMonth(),1)}
  renderTabs();renderCalendar();renderAgendaList();
}
function renderCalendar(){
  const y=state.cal.getFullYear(),m=state.cal.getMonth();
  document.getElementById('monthLabel').textContent=monthLabel(`${y}-${pad(m+1)}`);
  const first=new Date(y,m,1),start=(first.getDay()+6)%7,hoje=todayISO(),lista=atDaAba().filter(a=>a.status!=='Cancelado');
  let html=['SEG','TER','QUA','QUI','SEX','SÁB','DOM'].map(d=>`<div class="dayname">${d}</div>`).join('');
  for(let i=0;i<42;i++){
    const dt=new Date(y,m,1-start+i),key=isoOf(dt),out=dt.getMonth()!==m;
    const evs=lista.filter(a=>a.data===key).sort((a,b)=>a.hora.localeCompare(b.hora));
    html+=`<button type="button" class="daycell ${out?'muted':''} ${key===hoje?'today':''} ${key===state.selDate?'sel':''}" onclick="pickDay('${key}')" aria-label="${dt.toLocaleDateString('pt-BR')}, ${evs.length} atendimentos"><div class="daynum">${dt.getDate()}</div>${evs.slice(0,3).map(a=>`<div class="dayevent"><i style="background:${ESPEC[a.especialidade].cor}"></i>${hhmm(a.hora)} ${esc(nomePaciente(a.paciente_id).split(' ')[0])}</div>`).join('')}${evs.length>3?`<div class="more">+${evs.length-3} mais</div>`:''}</button>`;
  }
  document.getElementById('calendarGrid').innerHTML=html;
}
function renderAgendaList(){
  const qtxt=(document.getElementById('agSearch').value||'').toLowerCase(),st=document.getElementById('agStatus').value;
  const mes=`${state.cal.getFullYear()}-${pad(state.cal.getMonth()+1)}`;
  const rows=atDaAba().filter(a=>(state.selDate?a.data===state.selDate:a.data.startsWith(mes))&&(!st||a.status===st)&&(!qtxt||(nomePaciente(a.paciente_id)+' '+nomeMembro(a.profissional_email)).toLowerCase().includes(qtxt))).sort((a,b)=>(a.data+a.hora).localeCompare(b.data+b.hora));
  const aba=state.espec==='todas'?'todas as especialidades':ESPEC[state.espec].nome;
  document.getElementById('dayTitle').textContent=state.selDate?`Atendimentos de ${dateBR(state.selDate)}`:`Atendimentos de ${monthLabel(mes)}`;
  document.getElementById('daySub').textContent=`${rows.length} ${rows.length===1?'atendimento':'atendimentos'} · ${isProf()?ESPEC[me.especialidade].nome:aba}`;
  const showVal=isSocia(),showPag=veTudo(),showEsp=!isProf();
  document.getElementById('agHead').innerHTML=`<th>${state.selDate?'HORA':'DATA / HORA'}</th><th>PACIENTE</th>${showEsp?'<th>ESPECIALIDADE</th>':''}<th>PROFISSIONAL</th><th>CONVÊNIO</th>${showVal?'<th class="num">VALOR</th>':''}<th>STATUS</th>${showPag?'<th>PAGAMENTO</th>':''}<th>AÇÕES</th>`;
  const cols=6+(showVal?1:0)+(showPag?1:0)+(showEsp?1:0)-1;
  document.getElementById('agRows').innerHTML=rows.length?rows.map(a=>{const p=pacienteDe(a.paciente_id);return `<tr>
    <td><strong>${state.selDate?hhmm(a.hora):dateBR(a.data)}</strong>${state.selDate?`<br><small style="color:var(--muted)">${a.duracao} min</small>`:`<br><small style="color:var(--muted)">${hhmm(a.hora)}</small>`}</td>
    <td><div class="person"><div class="avatar">${initials(p?.nome)}</div><div><strong>${esc(p?.nome||'Paciente sem acesso')}</strong><small>${p?.responsavel?'Resp.: '+esc(p.responsavel):(p?.nascimento?idade(p.nascimento):'')}</small></div></div></td>
    ${showEsp?`<td>${tagEspec(a.especialidade)}</td>`:''}
    <td>${esc(nomeMembro(a.profissional_email))}</td>
    <td>${esc(nomeConvenio(a.convenio_id))}</td>
    ${showVal?`<td class="num money">${money(a.valor)}</td>`:''}
    <td><select class="inline ${statusClass(a.status)}" aria-label="Status" onchange="quickUpdate('${a.id}',{status:this.value})">${STATUS.map(s=>`<option ${a.status===s?'selected':''}>${s}</option>`).join('')}</select></td>
    ${showPag?`<td><button class="status ${a.pagamento==='Pago'?'s-pago':'s-pendente'}" style="border:0;cursor:pointer" onclick="quickUpdate('${a.id}',{pagamento:'${a.pagamento==='Pago'?'Pendente':'Pago'}'})" title="Clique para alternar">${a.pagamento}</button></td>`:''}
    <td><button class="btn btn-light btn-sm" onclick="editAtendimento('${a.id}')">Editar</button> <button class="btn btn-danger btn-sm" onclick="deleteAtendimento('${a.id}')">Excluir</button></td></tr>`}).join(''):`<tr><td colspan="${cols+1}" class="empty">Nenhum atendimento ${state.selDate?'neste dia':'neste mês'}${st||qtxt?' com esses filtros':''}.</td></tr>`;
}
async function quickUpdate(id,patch){const a=db.atendimentos.find(x=>x.id===id);if(!a)return;try{await salvar('atendimentos',{id,...patch},false);toast(patch.status?'Status: '+patch.status:'Pagamento: '+patch.pagamento)}catch(e){renderAll()}}

function openAtendimento(a={}){
  const novo=!a.id;
  const esps=especsVisiveis();
  const esp=a.especialidade||(state.espec!=='todas'?state.espec:esps[0]);
  const pacs=db.pacientes.slice().sort((x,y)=>x.nome.localeCompare(y.nome));
  if(!pacs.length){alert('Cadastre o paciente antes de marcar o atendimento.');showPage('pacientes');return}
  const convs=db.convenios.filter(c=>c.ativo||c.id===a.convenio_id);
  const pac0=pacienteDe(a.paciente_id)||null;
  const conv0=a.convenio_id||pac0?.convenio_id||convs.find(c=>/particular/i.test(c.nome))?.id||convs[0]?.id||'';
  const valor0=a.valor??(convenioDe(conv0)?.valor??50);
  openModal(novo?'Novo atendimento':'Editar atendimento',`<form id="atForm"><div class="formgrid">
    <div class="formgroup full"><label for="fPac">Paciente *</label><select id="fPac" name="paciente_id" required><option value="">Selecione</option>${pacs.map(p=>`<option value="${p.id}" ${a.paciente_id===p.id?'selected':''}>${esc(p.nome)}${p.responsavel?' · resp. '+esc(p.responsavel):''}</option>`).join('')}</select></div>
    <div class="formgroup"><label for="fEsp">Especialidade *</label><select id="fEsp" name="especialidade" ${isProf()?'disabled':''}>${esps.map(k=>`<option value="${k}" ${esp===k?'selected':''}>${ESPEC[k].nome}</option>`).join('')}</select></div>
    <div class="formgroup"><label for="fProf">Profissional</label><select id="fProf" name="profissional_email"></select></div>
    <div class="formgroup"><label for="fData">Data *</label><input class="field" id="fData" name="data" type="date" required value="${a.data||state.selDate||todayISO()}"></div>
    <div class="formgroup"><label for="fHora">Horário *</label><input class="field" id="fHora" name="hora" type="time" required value="${hhmm(a.hora)||'08:00'}"></div>
    <div class="formgroup"><label for="fDur">Duração (min)</label><input class="field" id="fDur" name="duracao" type="number" min="10" step="5" value="${a.duracao||50}"></div>
    <div class="formgroup"><label for="fConv">Convênio</label><select id="fConv" name="convenio_id">${convs.map(c=>`<option value="${c.id}" ${conv0===c.id?'selected':''}>${esc(c.nome)}${isProf()?'':' · '+money(c.valor)}</option>`).join('')}</select></div>
    <div class="formgroup ${isProf()?'hidden':''}"><label for="fValor">Valor da sessão (R$)</label><input class="field" id="fValor" name="valor" type="number" min="0" step="0.01" value="${valor0}" ${isSocia()?'':'readonly'}><span class="hint">${isSocia()?'Vem do convênio. Você pode ajustar só esta sessão.':'Vem do convênio. Só as sócias alteram.'}</span></div>
    <div class="formgroup"><label for="fStatus">Status</label><select id="fStatus" name="status">${STATUS.map(s=>`<option ${(a.status||'Agendado')===s?'selected':''}>${s}</option>`).join('')}</select></div>
    <div class="formgroup ${veTudo()?'':'hidden'}"><label for="fPag">Pagamento</label><select id="fPag" name="pagamento"><option ${a.pagamento!=='Pago'?'selected':''}>Pendente</option><option ${a.pagamento==='Pago'?'selected':''}>Pago</option></select></div>
    ${novo?`<div class="formgroup"><label for="fRep">Repetir toda semana</label><select id="fRep" name="repetir">${[1,2,3,4,6,8,10,12,16,20,24].map(n=>`<option value="${n}">${n===1?'Não repetir':n+' semanas'}</option>`).join('')}</select><span class="hint">Cria as próximas sessões no mesmo dia e horário.</span></div>`:''}
    <div class="formgroup full"><label for="fObs">Observações administrativas</label><textarea id="fObs" name="observacoes" rows="2" placeholder="Ex.: guia autorizada até março; vem com a avó">${esc(a.observacoes||'')}</textarea></div>
  </div><div class="modalactions"><button type="button" class="btn btn-light" onclick="closeModal()">Cancelar</button><button class="btn btn-primary" id="atSave">Salvar atendimento</button></div></form>`);
  const fEsp=document.getElementById('fEsp'),fProf=document.getElementById('fProf'),fConv=document.getElementById('fConv'),fValor=document.getElementById('fValor'),fPac=document.getElementById('fPac');
  const fillProf=()=>{const l=profissionaisDe(fEsp.value);const cur=a.profissional_email||(isProf()?me.email:'');fProf.innerHTML=(l.length?'':'<option value="">Nenhuma profissional cadastrada</option>')+(l.length>1||!l.length?'':'')+l.map(m=>`<option value="${m.email}" ${cur===m.email?'selected':''}>${esc(m.nome)}</option>`).join('')+(l.length&&!isProf()?'<option value="">A definir</option>':'');if(cur&&!l.some(m=>m.email===cur))fProf.insertAdjacentHTML('afterbegin',`<option value="${esc(cur)}" selected>${esc(nomeMembro(cur))}</option>`)};
  fillProf();fEsp.onchange=fillProf;
  fConv.onchange=()=>{const c=convenioDe(fConv.value);if(c)fValor.value=c.valor};
  fPac.onchange=()=>{const p=pacienteDe(fPac.value);if(novo&&p?.convenio_id&&convs.some(c=>c.id===p.convenio_id)){fConv.value=p.convenio_id;fConv.onchange()}};
  document.getElementById('atForm').onsubmit=ev=>saveAtendimento(ev,a);
}
async function saveAtendimento(e,orig){
  e.preventDefault();const f=new FormData(e.target),novo=!orig.id;
  const base={paciente_id:f.get('paciente_id'),especialidade:isProf()?me.especialidade:f.get('especialidade'),profissional_email:f.get('profissional_email')||null,data:f.get('data'),hora:f.get('hora'),duracao:Number(f.get('duracao')||50),convenio_id:f.get('convenio_id')||null,status:f.get('status'),observacoes:(f.get('observacoes')||'').trim()};
  base.valor=isSocia()?Number(f.get('valor')||0):(novo||base.convenio_id!==orig.convenio_id?Number(convenioDe(base.convenio_id)?.valor??50):Number(orig.valor));
  if(veTudo())base.pagamento=f.get('pagamento');
  const reps=novo?Number(f.get('repetir')||1):1;
  const linhas=[...Array(reps)].map((_,i)=>({...base,id:novo?uid():orig.id,data:addDays(base.data,i*7)}));
  if(base.profissional_email){const choques=linhas.filter(l=>db.atendimentos.some(x=>x.id!==l.id&&x.profissional_email===base.profissional_email&&x.data===l.data&&hhmm(x.hora)===l.hora&&x.status!=='Cancelado'));if(choques.length&&!confirm(`${nomeMembro(base.profissional_email)} já tem atendimento em ${choques.length===1?dateBR(choques[0].data):choques.length+' das datas'} às ${base.hora}. Salvar mesmo assim?`))return}
  const btn=document.getElementById('atSave');btn.disabled=true;
  try{
    if(novo&&reps>1){setSync('Salvando...');const saved=await q(sb.from(T.atendimentos).insert(linhas).select());db.atendimentos.push(...saved);setSync('Salvo');renderAll();closeModal();toast(`${saved.length} sessões marcadas, toda ${new Date(base.data+'T12:00:00').toLocaleDateString('pt-BR',{weekday:'long'})} às ${base.hora}.`);return}
    await salvar('atendimentos',linhas[0],novo);closeModal();toast('Atendimento salvo.');
  }catch(err){if(btn)btn.disabled=false;if(novo&&reps>1){setSync('Erro ao salvar',true);alert('Não foi possível salvar: '+friendly(err))}}
}
function editAtendimento(id){const a=db.atendimentos.find(x=>x.id===id);if(a)openAtendimento(a)}
async function deleteAtendimento(id){const a=db.atendimentos.find(x=>x.id===id);if(!a)return;if(!confirm(`Excluir o atendimento de ${nomePaciente(a.paciente_id)} em ${dateBR(a.data)} às ${hhmm(a.hora)}?\nSe a sessão só não aconteceu, prefira mudar o status para Cancelado ou Faltou.`))return;if(await excluir('atendimentos',id))toast('Atendimento excluído.')}

/* ===== Pacientes ===== */
function renderPacientes(){
  const qtxt=(document.getElementById('pacSearch').value||'').toLowerCase();
  const rows=db.pacientes.filter(p=>(p.nome+' '+(p.responsavel||'')+' '+(p.telefone||'')).toLowerCase().includes(qtxt));
  document.getElementById('pacRows').innerHTML=rows.length?rows.map(p=>{const esps=[...new Set(db.atendimentos.filter(a=>a.paciente_id===p.id).map(a=>a.especialidade))];return `<tr>
    <td><div class="person"><div class="avatar">${initials(p.nome)}</div><div><strong>${esc(p.nome)}</strong><small>${p.nascimento?dateBR(p.nascimento)+' · '+idade(p.nascimento):'Sem data de nascimento'}</small></div></div></td>
    <td>${esc(p.responsavel||'—')}</td><td>${esc(p.telefone||'—')}</td><td>${esc(nomeConvenio(p.convenio_id))}${p.carteirinha?`<br><small style="color:var(--muted)">Cart.: ${esc(p.carteirinha)}</small>`:''}</td>
    <td>${esps.length?esps.map(tagEspec).join(' '):'<span style="color:var(--muted)">—</span>'}</td>
    <td><button class="btn btn-light btn-sm" onclick="openAtendimento({paciente_id:'${p.id}',convenio_id:${p.convenio_id?`'${p.convenio_id}'`:'null'}})">Agendar</button> <button class="btn btn-light btn-sm" onclick="editPaciente('${p.id}')">Editar</button>${isSocia()?` <button class="btn btn-danger btn-sm" onclick="deletePaciente('${p.id}')">Excluir</button>`:''}</td></tr>`}).join(''):`<tr><td colspan="6" class="empty">${qtxt?'Nenhum paciente com essa busca.':isProf()?'Nenhum paciente com atendimento em '+ESPEC[me.especialidade].nome+' ainda.':'Nenhum paciente cadastrado.'}</td></tr>`;
}
function openPaciente(p={}){
  const convs=db.convenios.filter(c=>c.ativo||c.id===p.convenio_id);
  const def=p.id?p.convenio_id:(convs.find(c=>/particular/i.test(c.nome))?.id||'');
  openModal(p.id?'Editar paciente':'Novo paciente',`<form id="pacForm"><div class="formgrid">
    <div class="formgroup full"><label for="pNome">Nome da criança *</label><input class="field" id="pNome" name="nome" required value="${esc(p.nome||'')}"></div>
    <div class="formgroup"><label for="pNasc">Data de nascimento</label><input class="field" id="pNasc" name="nascimento" type="date" max="${todayISO()}" value="${esc(p.nascimento||'')}"></div>
    <div class="formgroup"><label for="pResp">Responsável</label><input class="field" id="pResp" name="responsavel" value="${esc(p.responsavel||'')}" placeholder="Nome da mãe, pai ou responsável"></div>
    <div class="formgroup"><label for="pTel">Telefone (WhatsApp)</label><input class="field" id="pTel" name="telefone" value="${esc(p.telefone||'')}" placeholder="(00) 00000-0000"></div>
    <div class="formgroup"><label for="pEmail">E-mail do responsável</label><input class="field" id="pEmail" name="email" type="email" value="${esc(p.email||'')}"></div>
    <div class="formgroup"><label for="pConv">Convênio</label><select id="pConv" name="convenio_id"><option value="">Sem convênio definido</option>${convs.map(c=>`<option value="${c.id}" ${def===c.id?'selected':''}>${esc(c.nome)}</option>`).join('')}</select></div>
    <div class="formgroup"><label for="pCart">Nº da carteirinha</label><input class="field" id="pCart" name="carteirinha" value="${esc(p.carteirinha||'')}"></div>
    <div class="formgroup full"><label for="pObs">Observações administrativas</label><textarea id="pObs" name="observacoes" rows="2" placeholder="Ex.: prefere horários pela manhã; quem busca é a avó">${esc(p.observacoes||'')}</textarea><span class="hint">Sem informações clínicas ou de evolução: este não é um prontuário.</span></div>
  </div><div class="modalactions"><button type="button" class="btn btn-light" onclick="closeModal()">Cancelar</button><button class="btn btn-primary">Salvar paciente</button></div></form>`);
  document.getElementById('pacForm').onsubmit=async ev=>{ev.preventDefault();const f=new FormData(ev.target);const row={id:p.id||uid(),nome:f.get('nome').trim(),nascimento:f.get('nascimento')||null,responsavel:f.get('responsavel').trim(),telefone:f.get('telefone').trim(),email:f.get('email').trim(),convenio_id:f.get('convenio_id')||null,carteirinha:f.get('carteirinha').trim(),observacoes:f.get('observacoes').trim()};try{await salvar('pacientes',row,!p.id);closeModal();toast('Paciente salvo.')}catch(e){}};
}
function editPaciente(id){const p=pacienteDe(id);if(p)openPaciente(p)}
async function deletePaciente(id){const p=pacienteDe(id);if(!p)return;if(db.atendimentos.some(a=>a.paciente_id===id)){alert('Este paciente tem atendimentos lançados. Para manter o histórico e o financeiro, ele não pode ser excluído.');return}if(!confirm(`Excluir ${p.nome}?`))return;if(await excluir('pacientes',id))toast('Paciente excluído.')}

/* ===== Financeiro ===== */
function finShift(n){state.fin=addMonths(state.fin||todayISO().slice(0,7),n);renderFinanceiro()}
function finToday(){state.fin=todayISO().slice(0,7);renderFinanceiro()}
function renderFinanceiro(){
  const mes=state.fin||(state.fin=todayISO().slice(0,7));
  document.getElementById('finLabel').textContent=monthLabel(mes);
  const l=db.atendimentos.filter(a=>a.data.startsWith(mes)&&a.status!=='Cancelado');
  const real=l.filter(a=>a.status==='Realizado'),falt=l.filter(a=>a.status==='Faltou');
  const sum=arr=>arr.reduce((s,a)=>s+Number(a.valor||0),0);
  document.getElementById('fin_fPrev').textContent=money(sum(l));
  document.getElementById('fin_fReal').textContent=money(sum(real));
  document.getElementById('fin_fRealFoot').textContent=`${real.length} ${real.length===1?'sessão realizada':'sessões realizadas'}`;
  document.getElementById('fin_fRec').textContent=money(sum(real.filter(a=>a.pagamento==='Pago')));
  document.getElementById('fin_fPend').textContent=money(sum(real.filter(a=>a.pagamento!=='Pago')));
  document.getElementById('fin_fFaltas').textContent=falt.length;
  document.getElementById('fin_fFaltasFoot').textContent=l.length?`${Math.round(falt.length/l.length*100)}% dos agendamentos`:'Sem agendamentos';
  document.getElementById('fin_fEspec').innerHTML=Object.keys(ESPEC).map(k=>{const r=real.filter(a=>a.especialidade===k);return `<tr><td>${tagEspec(k)} ${ESPEC[k].nome}</td><td class="num">${r.length}</td><td class="num">${falt.filter(a=>a.especialidade===k).length}</td><td class="num money">${money(sum(r))}</td><td class="num">${money(sum(r.filter(a=>a.pagamento==='Pago')))}</td></tr>`}).join('');
  const porConv={};real.forEach(a=>{const k=a.convenio_id||'_';(porConv[k]=porConv[k]||[]).push(a)});
  const conv=Object.entries(porConv).sort((a,b)=>sum(b[1])-sum(a[1]));
  document.getElementById('fin_fConv').innerHTML=conv.length?conv.map(([k,arr])=>`<tr><td>${esc(k==='_'?'Sem convênio':nomeConvenio(k))}</td><td class="num">${arr.length}</td><td class="num money">${money(sum(arr))}</td></tr>`).join(''):'<tr><td colspan="3" class="empty">Nenhuma sessão realizada neste mês.</td></tr>';
  const porProf={};[...real,...falt].forEach(a=>{const k=a.profissional_email||'_';(porProf[k]=porProf[k]||[]).push(a)});
  const prof=Object.entries(porProf).sort((a,b)=>sum(b[1].filter(x=>x.status==='Realizado'))-sum(a[1].filter(x=>x.status==='Realizado')));
  document.getElementById('fin_fProf').innerHTML=prof.length?prof.map(([k,arr])=>{const r=arr.filter(a=>a.status==='Realizado');return `<tr><td>${esc(k==='_'?'Sem profissional definido':nomeMembro(k))}</td><td>${tagEspec(arr[0].especialidade)}</td><td class="num">${r.length}</td><td class="num">${arr.length-r.length}</td><td class="num money">${money(sum(r))}</td></tr>`}).join(''):'<tr><td colspan="5" class="empty">Nenhuma sessão realizada neste mês.</td></tr>';
  const pend=real.filter(a=>a.pagamento!=='Pago').sort((a,b)=>(a.data+a.hora).localeCompare(b.data+b.hora));
  document.getElementById('fin_fPendRows').innerHTML=pend.length?pend.map(a=>`<tr><td>${dateBR(a.data)}</td><td>${esc(nomePaciente(a.paciente_id))}</td><td>${tagEspec(a.especialidade)}</td><td>${esc(nomeConvenio(a.convenio_id))}</td><td class="num money">${money(a.valor)}</td><td><button class="btn btn-green btn-sm" onclick="quickUpdate('${a.id}',{pagamento:'Pago'})">Marcar pago</button></td></tr>`).join(''):'<tr><td colspan="6" class="empty">Nenhum pagamento pendente neste mês.</td></tr>';
}

/* ===== Convênios ===== */
function renderConvenios(){
  document.getElementById('convRows').innerHTML=db.convenios.length?db.convenios.map(c=>{const n=db.pacientes.filter(p=>p.convenio_id===c.id).length;return `<tr><td><strong>${esc(c.nome)}</strong></td><td class="num money">${money(c.valor)}</td><td class="num">${n}</td><td><span class="status ${c.ativo?'s-realizado':'s-cancelado'}">${c.ativo?'Ativo':'Inativo'}</span></td><td><button class="btn btn-light btn-sm" onclick="openConvenio(db.convenios.find(x=>x.id==='${c.id}'))">Editar</button> <button class="btn btn-danger btn-sm" onclick="deleteConvenio('${c.id}')">Excluir</button></td></tr>`}).join(''):'<tr><td colspan="5" class="empty">Nenhum convênio cadastrado.</td></tr>';
}
function openConvenio(c={}){
  openModal(c.id?'Editar convênio':'Novo convênio',`<form id="convForm"><div class="formgrid">
    <div class="formgroup full"><label for="cNome">Nome do convênio *</label><input class="field" id="cNome" name="nome" required value="${esc(c.nome||'')}" placeholder="Ex.: Unimed, Particular"></div>
    <div class="formgroup"><label for="cValor">Valor por sessão (R$) *</label><input class="field" id="cValor" name="valor" type="number" min="0" step="0.01" required value="${c.valor??50}"></div>
    <div class="formgroup"><label for="cAtivo">Situação</label><select id="cAtivo" name="ativo"><option value="1" ${c.ativo!==false?'selected':''}>Ativo</option><option value="0" ${c.ativo===false?'selected':''}>Inativo (não aparece em novos atendimentos)</option></select></div>
  </div><div class="modalactions"><button type="button" class="btn btn-light" onclick="closeModal()">Cancelar</button><button class="btn btn-primary">Salvar convênio</button></div></form>`);
  document.getElementById('convForm').onsubmit=async ev=>{ev.preventDefault();const f=new FormData(ev.target);try{await salvar('convenios',{id:c.id||uid(),nome:f.get('nome').trim(),valor:Number(f.get('valor')),ativo:f.get('ativo')==='1'},!c.id);closeModal();toast('Convênio salvo.')}catch(e){}};
}
async function deleteConvenio(id){const c=convenioDe(id);if(!c)return;if(db.atendimentos.some(a=>a.convenio_id===id)||db.pacientes.some(p=>p.convenio_id===id)){if(confirm(`${c.nome} já está em pacientes ou atendimentos. Em vez de excluir, deixar como inativo?`)){await salvar('convenios',{id,ativo:false},false);toast('Convênio inativado.')}return}if(!confirm(`Excluir o convênio ${c.nome}?`))return;if(await excluir('convenios',id))toast('Convênio excluído.')}

/* ===== Equipe ===== */
function renderEquipe(){
  const ord={socia:0,secretaria:1,profissional:2};
  const rows=db.membros.slice().sort((a,b)=>ord[a.papel]-ord[b.papel]||a.nome.localeCompare(b.nome));
  document.getElementById('equipeRows').innerHTML=rows.map(m=>`<tr><td><div class="person"><div class="avatar">${initials(m.nome)}</div><strong>${esc(m.nome)}${m.email===me.email?' <small style="display:inline;color:var(--muted)">(você)</small>':''}</strong></div></td><td>${esc(m.email)}</td><td>${PAPEL[m.papel]}</td><td>${m.especialidade?tagEspec(m.especialidade)+' '+ESPEC[m.especialidade].nome:'<span style="color:var(--muted)">Todas</span>'}</td><td><span class="status ${m.ativo?'s-realizado':'s-cancelado'}">${m.ativo?'Ativo':'Desativado'}</span></td><td><button class="btn btn-light btn-sm" onclick="openMembro(membroDe('${m.email}'))">Editar</button>${m.email!==me.email?` <button class="btn btn-danger btn-sm" onclick="deleteMembro('${m.email}')">Remover</button>`:''}</td></tr>`).join('');
}
function openMembro(m={}){
  const editando=!!m.email,euMesma=m.email===me.email;
  openModal(editando?'Editar acesso':'Novo acesso',`<form id="memForm"><div class="formgrid">
    <div class="formgroup full"><label for="mNome">Nome *</label><input class="field" id="mNome" name="nome" required value="${esc(m.nome||'')}"></div>
    <div class="formgroup full"><label for="mEmail">E-mail de acesso *</label><input class="field" id="mEmail" name="email" type="email" required value="${esc(m.email||'')}" ${editando?'readonly':''}>${editando?'<span class="hint">Para trocar o e-mail, remova este acesso e cadastre o novo.</span>':''}</div>
    <div class="formgroup"><label for="mPapel">Papel *</label><select id="mPapel" name="papel" ${euMesma?'disabled':''}>${Object.entries(PAPEL).map(([k,v])=>`<option value="${k}" ${(m.papel||'profissional')===k?'selected':''}>${v}</option>`).join('')}</select></div>
    <div class="formgroup" id="mEspWrap"><label for="mEsp">Especialidade *</label><select id="mEsp" name="especialidade">${Object.entries(ESPEC).map(([k,v])=>`<option value="${k}" ${m.especialidade===k?'selected':''}>${v.nome}</option>`).join('')}</select></div>
    <div class="formgroup"><label for="mAtivo">Situação</label><select id="mAtivo" name="ativo" ${euMesma?'disabled':''}><option value="1" ${m.ativo!==false?'selected':''}>Ativo</option><option value="0" ${m.ativo===false?'selected':''}>Desativado (não consegue entrar)</option></select></div>
  </div><div class="modalactions"><button type="button" class="btn btn-light" onclick="closeModal()">Cancelar</button><button class="btn btn-primary">Salvar acesso</button></div></form>`);
  const papel=document.getElementById('mPapel'),wrap=document.getElementById('mEspWrap');
  const sync=()=>wrap.classList.toggle('hidden',papel.value!=='profissional');sync();papel.onchange=sync;
  document.getElementById('memForm').onsubmit=async ev=>{ev.preventDefault();const f=new FormData(ev.target);const p=euMesma?m.papel:f.get('papel');const row={email:(editando?m.email:f.get('email')).trim().toLowerCase(),nome:f.get('nome').trim(),papel:p,especialidade:p==='profissional'?f.get('especialidade'):null,ativo:euMesma?true:f.get('ativo')==='1'};if(!editando&&membroDe(row.email)){alert('Esse e-mail já tem acesso.');return}try{await salvar('membros',row,!editando,'email');closeModal();toast(editando?'Acesso atualizado.':`Acesso criado. ${row.nome.split(' ')[0]} já pode entrar em "Primeiro acesso".`)}catch(e){}};
}
async function deleteMembro(email){const m=membroDe(email);if(!m)return;if(!confirm(`Remover o acesso de ${m.nome}? Os atendimentos dela continuam no histórico.\nSe for só uma pausa, prefira editar e desativar.`))return;if(await excluir('membros',email,'email'))toast('Acesso removido.')}

/* ===== Modal ===== */
function openModal(title,body){document.getElementById('modalTitle').textContent=title;document.getElementById('modalBody').innerHTML=body;document.getElementById('modalBack').classList.add('open');setTimeout(()=>document.querySelector('#modalBody input:not([readonly]),#modalBody select')?.focus(),50)}
function closeModal(){document.getElementById('modalBack').classList.remove('open')}
document.getElementById('modalBack').addEventListener('click',e=>{if(e.target.id==='modalBack')closeModal()});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeModal()});

/* ===== Eventos ===== */
document.getElementById('authForm').addEventListener('submit',handleAuth);
document.getElementById('authToggle').addEventListener('click',toggleAuthMode);
document.getElementById('forgotButton').addEventListener('click',sendRecovery);
if(sb)sb.auth.onAuthStateChange((ev)=>{if(ev==='PASSWORD_RECOVERY')showRecovery();else if(ev==='SIGNED_OUT'){me=null;show('authScreen')}});
/* Recarrega quando a pessoa volta para a aba, para ver o que a equipe lançou */
let lastLoad=0;document.addEventListener('visibilitychange',()=>{if(document.visibilityState==='visible'&&me&&Date.now()-lastLoad>30000){lastLoad=Date.now();reloadData()}});
setInterval(()=>{if(me&&document.visibilityState==='visible'&&!document.getElementById('modalBack').classList.contains('open'))reloadData()},120000);
init();
</script>
</body>
</html>
