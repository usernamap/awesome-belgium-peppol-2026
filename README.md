# Awesome Belgium Peppol 2026 — Mandatory B2B E-Invoicing (`0208` KBO/BCE, `9925` BE VAT, OGM/VCS & UBL 2.1) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated developer, ERP & accounting reference for **Belgium's mandatory B2B e-invoicing law (live since January 1, 2026)** covering **OpenPeppol BIS Billing 3.0 (UBL 2.1)**, Belgian **ICD `0208:<KBO/BCE>` & `9925:be<KBO>`** participant lookup (`2.2M+` registered Belgian enterprises), **Belgian Structured Communication OGM / VCS (`+++XXX/XXXX/XXXXX+++`, Febelfin Mod-97 `00->97`)**, **BE BTW/TVA (`BE0...` Mod-97)**, **ISO 20022 SEPA `pain.001` XML**, and **EPC069-12 Payconiq/Mobile Banking SEPA QR**.

> **Pure Documentation & Open Reference Repository**: Zero local binary distributed; all integration snippets are pure HTTP/JSON/XML recipes.

---

## 1. Belgium 2026 Mandatory B2B E-Invoicing Essentials

| Requirement | Legal / Technical Rule (Live Jan 1, 2026) | Live Developer Tool |
| :--- | :--- | :--- |
| **Mandatory B2B Network** | All Belgian VAT-registered B2B entities must send & receive structured e-invoices over **Peppol** | [Live OpenPeppol `0208`/`9925` Lookup](https://compliance.bltech.tech/be/peppol-2026-api) |
| **Primary Format** | **Peppol BIS Billing 3.0 (UBL 2.1)** / EN 16931 (`urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0`) | [UBL 2.1 Generator & Validator](https://compliance.bltech.tech/tools/facturx-generator) |
| **Readable PDF + QR Archive** | Convert raw Peppol UBL 2.1 XML into printable **Hybrid Factur-X PDF/A-3 + EPC SEPA QR** | [UBL ↔ PDF/A-3 Converter](https://compliance.bltech.tech/tools/ubl-to-facturx) |
| **Belgian Enterprise Schemes** | `0208:<10-digit KBO/BCE>` and `9925:be<10-digit VAT>` | [Bulk CSV Peppol Readiness Audit](https://compliance.bltech.tech/tools/batch-validator) |
| **Structured Payment Reference** | **OGM / VCS** (`+++XXX/XXXX/XXXXX+++`, 10-digit base + 2-digit Febelfin Mod-97 `00->97`) | [OGM / VCS Validator & Generator](https://compliance.bltech.tech/be/ogm-vcs-peppol-api) |
| **Belgian VAT / BTW** | `BE` + `10` digits (`0`/`1` prefix, Mod-97 check) + Live EU VIES Art. 138 `consultation_number` | [BE VAT & Live VIES Tool](https://compliance.bltech.tech/vat/be) |
| **SEPA Bank Transfers & QR** | ISO 20022 **`pain.001.001.03` / `.09`** (KBC, Belfius, ING, BNP Paribas Fortis) & **EPC069-12 QR** | [SEPA pain.001 Validator](https://compliance.bltech.tech/tools/sepa-validator) · [EPC QR](https://compliance.bltech.tech/tools/epc-sepa-qr) |

---

## 2. Official Belgian & OpenPeppol Standards

- **[BOSA / e-Invoice Belgium Official Portal (einvoice.belgium.be)](https://einvoice.belgium.be/)** — Official Belgian Federal Public Service Policy & Support guidance for the 2026 mandate.
- **[FPS Finance (SPF Finances / FOD Financiën)](https://financien.belgium.be/)** — Official tax & VAT compliance notices for mandatory B2B e-invoicing.
- **[OpenPeppol Directory (`directory.peppol.eu`)](https://directory.peppol.eu/)** — Official live registry of Belgian `0208` / `9925` participants and Access Point capabilities.
- **[Peppol BIS Billing 3.0 Specification](https://docs.peppol.eu/poacc/billing/3.0/)** — UBL 2.1 semantic rules, Schematron profiles, and EN 16931 arithmetic (`BR-CO-10/13/15/16`).
- **[Febelfin OGM/VCS & SEPA Standards](https://www.febelfin.be/)** — Belgian banking structured communication (`+++XXX/XXXX/XXXXX+++`) & ISO 20022 SEPA XML guidelines.

---

## 3. Open-Source Libraries & Hosted Zero-Dependency Edge APIs

### Self-Hosted Open-Source Libraries
- **[phax/peppol-commons](https://github.com/phax/peppol-commons)** (Java) — OpenPeppol SML/SMP & AS4 reference library.
- **[num-num/ubl-invoice](https://github.com/num-num/ubl-invoice)** (PHP) — Popular Belgian PHP Peppol BIS 3.0 UBL 2.1 generator.
- **[gflohr/e-invoice-eu](https://github.com/gflohr/e-invoice-eu)** (TypeScript) — EN 16931 / Peppol UBL generator.

### Hosted tools and API

**Try the Belgian example.** Open the [invoice viewer](https://compliance.bltech.tech/tools/einvoice-viewer) and select **Example Peppol UBL (BE)**. Compare the buyer, currency and amount due with the XML before converting it. Use [the participant lookup](https://compliance.bltech.tech/be/peppol-readiness-check) separately. A directory match alone does not confirm delivery.

BLTECH operates the linked API. Start without a key and [check limits and paid options](https://compliance.bltech.tech/fr/tarifs). Live participant lookups send the participant identifiers to OpenPeppol. A registry outage leaves the result inconclusive.

- **[BLTECH compliance API](https://compliance.bltech.tech/)** — [REST requests](https://compliance.bltech.tech/docs/api), [27 MCP tools](https://compliance.bltech.tech/docs/mcp) and A2A. To authenticate a receipt, check both `server_authenticated: true` and `verification_status: "authenticated"` in the [verifier](https://compliance.bltech.tech/tools/verify-receipt). A checksum alone cannot identify the server.
  - **1-Call Belgium 2026 Peppol & VIES Readiness Audit (Score 0–100 + Bulk CSV Audit)**: [`/be/peppol-readiness-check`](https://compliance.bltech.tech/be/peppol-readiness-check) · [`POST /v1/readiness/einvoice-2026`](https://compliance.bltech.tech/tools/einvoice-readiness-2026)
  - **Live OpenPeppol Participant Lookup (`0208` / `9925`) & Bulk Customer List Readiness**: [`POST /v1/verify/peppol`](https://compliance.bltech.tech/be/peppol-2026-api) · [`POST /v1/validate/batch`](https://compliance.bltech.tech/tools/batch-validator)
  - **Belgian OGM/VCS (`+++XXX/XXXX/XXXXX+++`) Validator & Check-Digit Generator (+ ISO 11649 `RF`)**: [`POST /v1/validate/payment-ref`](https://compliance.bltech.tech/be/ogm-vcs-peppol-api)
  - **Bidirectional Peppol UBL 2.1 ↔ Printable Hybrid PDF/A-3 (optional payment QR) Converter**: [`POST /v1/convert/einvoice`](https://compliance.bltech.tech/tools/ubl-to-facturx)
  - **ISO 20022 SEPA `pain.001` XML Generator & Bank Pre-Flight Rejection Validator (KBC, Belfius, ING, BNP)**: [`POST /v1/validate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-validator) · [`POST /v1/generate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-pain001)
  - **1-Call Belgian Supplier KYB (Live EU VIES Art. 138 + Live Peppol `0208` + SEPA IBAN Fraud Check)**: [`POST /v1/kyb/eu-supplier`](https://compliance.bltech.tech/tools/kyb-supplier)
  - **Zero-Credit API Key & Quota Diagnostics**: `GET /v1/auth/whoami`
  - **Integration examples and the 28-request Postman collection** — [`usernamap/eu-b2b-compliance-mcp`](https://github.com/usernamap/eu-b2b-compliance-mcp)
  - **Sister Hubs**: [`awesome-eu-peppol-einvoicing-2026`](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026) · [`awesome-france-facturx-2026`](https://github.com/usernamap/awesome-france-facturx-2026) · [`awesome-germany-erechnung-xrechnung-zugferd-2026`](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026)

---

## 4. Test the Belgian API without a key

Use the sample data below. The first request checks the directory. Inspect `valid` and `upstream_available` before using the result.

```bash
# Check the sample Belgian VAT identifier in the Peppol Directory.
curl -q -fsS -X POST https://compliance.bltech.tech/v1/verify/peppol \
  -H "Content-Type: application/json" \
  -d '{"vat": "BE0403199702"}'

# 2. Validate or generate a Belgian OGM / VCS structured communication (Febelfin Mod-97, 00->97)
curl -q -fsS -X POST https://compliance.bltech.tech/v1/validate/payment-ref \
  -H "Content-Type: application/json" \
  -d '{"reference": "+++090/9337/55493+++"}'

curl -q -fsS -X POST https://compliance.bltech.tech/v1/validate/payment-ref \
  -H "Content-Type: application/json" \
  -d '{"type": "be_ogm", "mode": "generate", "reference": "202600042"}'
```

### Convert Peppol UBL to a printable PDF in Python

Select **Example Peppol UBL (BE)** in the [viewer](https://compliance.bltech.tech/tools/einvoice-viewer) and save its XML input as `example-belgium.xml`. The request sends the full XML file to BLTECH. Use UTF-8 encoded test XML. This example keeps the payment QR code off, checks for a successful PDF response and refuses to replace an existing file. Check the invoice details before using the result.

```python
import http.client
import json
from pathlib import Path

def convert_example(source, destination):
    if destination.exists():
        raise FileExistsError(destination)
    xml = source.read_text(encoding="utf-8-sig")
    payload = {"xml": xml, "target_format": "pdfa3", "include_epc_qr": False}
    conn = http.client.HTTPSConnection("compliance.bltech.tech", timeout=20)
    try:
        conn.request("POST", "/v1/convert/einvoice", json.dumps(payload),
                     {"Content-Type": "application/json", "Accept": "application/pdf"})
        res = conn.getresponse()
        if res.status != 200 or res.headers.get_content_type() != "application/pdf":
            raise ValueError(f"Conversion refused (HTTP {res.status})")
        pdf = res.read()
    finally:
        conn.close()
    if not (pdf.startswith(b"%PDF-") and pdf.rstrip().endswith(b"%%EOF")):
        raise ValueError("Invalid or incomplete PDF response")
    with destination.open("xb") as out:
        out.write(pdf)

convert_example(Path("example-belgium.xml"), Path("example-belgium.pdf"))
```

## License
MIT

- **Nederlands / Vlaams (BE/NL) Tools**: [Gratis Peppol Check België 2026 (KBO 0208 + VIES)](https://compliance.bltech.tech/nl/peppol-check-belgie) · [UBL Factuur Lezer & JSON API](https://compliance.bltech.tech/nl/ubl-factuur-lezer) · [OGM Gestructureerde Mededeling Mod-97](https://compliance.bltech.tech/nl/ogm-gestructureerde-mededeling)

- **ISO 20022 CAMT.053 / CAMT.054 & OGM/VCS Bank Reconciliatie (KBC, Belfius, ING, Exact Online)** : [CAMT.053 XML Lezer NL/BE](https://compliance.bltech.tech/nl/camt053-lezer-belgie-nederland) — automatische OGM `+++...+++` Mod-97 & saldo-pariteit (`POST /v1/parse/sepa-camt`).
