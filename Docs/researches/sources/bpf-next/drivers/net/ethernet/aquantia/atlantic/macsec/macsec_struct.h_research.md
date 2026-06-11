# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_struct.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_struct.h`
Purpose/symbols: Typed logical schemas for every MACsec record and counter block exposed by `macsec_api.c`, with detailed field-level documentation for control, classification, SC/SA/key tables, and ingress/egress MIBs.
Dependencies/integration: Serves as the source-level contract between API callers and the pack/unpack routines in `macsec_api.c`.
Risks/study notes: These are logical field containers rather than on-wire/on-register layouts, so correctness depends entirely on the manual serializers; the comments are the main study resource for understanding meaning of packed bitfields.
