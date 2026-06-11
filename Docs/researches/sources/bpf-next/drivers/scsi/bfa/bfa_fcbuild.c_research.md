# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.c

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.c`
- Purpose: frame-construction/parsing helper implementation for ELS, BLS, CT/name-server, FDMI, RNID, RPSC, and related FC control payloads.
- Important symbols/config: `fcbuild_init()` seeds reusable static templates (`fc_els_req_tmpl`, `fc_bls_rsp_tmpl`, `plogi_tmpl`, `prli_tmpl`, etc.); builder functions like `fc_plogi_build`, `fc_prli_build`, `fc_scr_build`, `fc_gidpn_build`, `fc_rftid_build`, `fc_rspnid_build`, and `fc_fdmi_reqhdr_build` synthesize outbound frames; parsers are intentionally narrow (`fc_plogi_parse`, `fc_prli_rsp_parse`, `fc_adisc_rsp_parse`).
- Dependencies: uses `bfa_fcbuild.h`, which in turn pulls in FC protocol and FCS role definitions.
- Integration role: this is a protocol serialization layer used by higher login/discovery/name-server code so those paths can populate spec-correct FC headers/payloads without duplicating wire-format logic.
- Risks: all template-based builders require `fcbuild_init()` to have run first; buffer sizing is caller-owned; parse functions validate only a subset of fields; `fc_adisc_rsp_parse()` ignores its `node_name` parameter and only compares `orig_port_name`; `fc_prli_acc_build()` accepts a `role` parameter but does not use it in the visible implementation.
- Study notes: compare each builder with the corresponding struct in `bfa_fc.h`; the static templates make the common FC header defaults easy to audit.
