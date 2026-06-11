# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_values.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_values.h`
- Purpose: symbolic value catalog for selected register fields, mostly modal/enum-style hardware values rather than raw addresses or generic bit encoders.
- Important symbols/configuration: SGE mode/value constants (`RXPKTCPLMODE_SPLIT_X`, `INGPADBOUNDARY_*`, `FETCHBURST*`, `HOSTFCMODE_*`, `CIDXFLUSHTHRESH_*`, `RSPD_TYPE_*`), congestion-manager mode values (`CONMCTXT_*`), BAR2 user-doorbell layout (`SGE_UDB_*`), mailbox owner values (`X_MBOWNER_*`), PCIe window shifts, and compressed filter tuple widths/bit subfields (`FT_*`).
- Dependencies: no includes; intended to layer on top of the field definitions in `t4_regs.h` and tuple-related logic elsewhere.
- Integration role: provides the canonical “named value” side of register programming, making caller code use symbolic encodings instead of bare integers.
- Risks: coverage is selective, so callers still need `t4_regs.h` for shifts/masks. Some values are generation-specific (`T6_*`) and easy to mix with older encodings. There is no type checking or validation.
- Study notes: treat this as the semantic companion to `t4_regs.h`: `t4_regs.h` defines where bits live; `t4_values.h` defines which values are meaningful to put there.
