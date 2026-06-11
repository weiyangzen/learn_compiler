# Research: sources/bpf-next/tools/certs/print-cert-tbs-hash.sh

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/certs/print-cert-tbs-hash.sh`
- Purpose: computes the TBSCertificate hash used for blacklist key descriptions.
- Important symbols/config: strict shell mode, `RANGE_AND_DIGEST_RE`, DER/PEM autodetection via `openssl x509`, ASN.1 parsing via `openssl asn1parse`, and digest normalization against `openssl list -digest-commands`.
- Dependencies/integration: shell pipeline around OpenSSL, `sed`, `dd`, `awk`. Output is intended to feed kernel blacklist-keyring workflows.
- Risks/study notes: ASN.1 parsing is line-format dependent and assumes specific `openssl asn1parse` output shapes. It is operational tooling rather than library code, so portability and quoting are more relevant than algorithmic complexity.
