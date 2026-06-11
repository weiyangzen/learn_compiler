# Research: sources/bpf-next/net/netfilter/xt_AUDIT.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_AUDIT.c`
- Purpose: xtables `AUDIT` target that emits audit records for matching packets.
- Key symbols: `audit_tg()`, bridge wrapper `audit_tg_ebt()`, `audit_tg_check()`, dual registration for `NFPROTO_UNSPEC` and `NFPROTO_BRIDGE`.
- Dependencies: Linux audit subsystem (`audit_log_start`, `audit_log_nf_skb`), `xt_audit_info.type` validation.
- Integration role: target is side-effect only and always returns continue (`XT_CONTINUE`/`EBT_CONTINUE`).
- Risks/study notes: `type` is validated but unused in the target body shown here; behavior is gated by global `audit_enabled`, so rules can become no-ops when auditing is off.
