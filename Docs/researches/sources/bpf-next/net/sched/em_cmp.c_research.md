# Research: sources/bpf-next/net/sched/em_cmp.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_cmp.c`
Purpose: minimal ematch for comparing one 8/16/32-bit field from packet data against a constant using `EQ/LT/GT`.

Important symbols/configuration: `tcf_em_cmp` carries layer, offset, alignment, transform flag, mask, operand, and value. `cmp_needs_transformation()` controls endian conversion for 16/32-bit values.

Dependencies: generic tc packet pointer helpers (`tcf_get_base_ptr`, `tcf_valid_offset`), unaligned big-endian accessors, and ematch core.

Integration role: `em_cmp_match()` fetches one scalar at the requested layer/offset, optionally endian-transforms, masks it, and applies the selected comparison operator. Registration uses fixed `datalen = sizeof(struct tcf_em_cmp)`.

Risks: semantics depend on userspace specifying `TCF_EM_CMP_TRANS` correctly; unsupported `align` values fail closed; only fixed-width scalar compares are supported.

Study notes: this is one of the simplest ematches and is a good reference for “fixed datalen, no custom change/dump” registration style.
