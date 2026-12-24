# tenantree für Codex

tenantree verbindet Codex mit der SAP Business Technology Platform (SAP BTP) Ihres Unternehmens: Landschaften wählen, Anmeldung am eigenen SAP Cloud Identity Services (IAS), Administration der BTP-Dienste mit Freigabe durch Menschen und lückenlosem Protokoll.

Dieses Repository ist der Plugin-Marketplace von tenantree für Codex. Es enthält keine kundenspezifische Konfiguration; welche Landschaften Sie sehen, legt Ihr Unternehmen im Tenantree-Portal fest. Das Plugin für Claude Code finden Sie unter https://github.com/tenantree-de/claude-plugin.

## Voraussetzungen

- Codex in einer aktuellen Version (`codex --version`); Installation: https://developers.openai.com/codex/cli
- Ein Zugang zum Tenantree-Portal: https://portal.tenantree.de (Anfrage über https://tenantree.de/kontakt.html)

## Installation

```
codex plugin marketplace add tenantree-de/codex-plugin
codex plugin add tenantree@tenantree
codex mcp login tenantree
```

Der letzte Befehl öffnet Ihren Browser zur Anmeldung. Starten Sie danach eine neue Codex-Sitzung.

## Aktualisieren

```
codex plugin marketplace upgrade tenantree
codex plugin add tenantree@tenantree
```

## Einrichtung

Die vollständige Einrichtung (SAP Cloud Identity Services, Anwendung „tenantree“, Gruppen, Portal) beschreibt die Anleitung im Portal. Eine Kontextdatei, mit der ein KI-Assistent Sie Schritt für Schritt durch die Einrichtung führt: https://portal.tenantree.de/tenantree-einrichtung-kontext.md

## Was das Plugin enthält

- MCP-Server `tenantree` (https://portal.tenantree.de/mcp) mit Anmeldung per OAuth
- Skill mit den Arbeitsregeln (genau ein aktives Ziel, Bestätigung vor Änderungen an Produktionssystemen, Freigabe im Browser, keine Geheimnisse im Chat)

## Kontakt und Rechtliches

Sandner Consulting, Inh. Jonathan Sandner · kontakt@tenantree.de · [Impressum](https://tenantree.de/impressum.html) · [Datenschutz](https://tenantree.de/datenschutz.html)

Die Nutzung von tenantree setzt einen Vertrag mit Sandner Consulting voraus. Siehe LICENSE.
