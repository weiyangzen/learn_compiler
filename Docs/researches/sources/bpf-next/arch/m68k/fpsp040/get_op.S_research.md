# Research: sources/bpf-next/arch/m68k/fpsp040/get_op.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/get_op.S`
- Purpose: preprocesses operands for unsupported/unimplemented instructions by classifying opclass, unpacking packed decimals, normalizing unnormals, and retagging denormals/normals before either software completion or hardware retry.
- Important symbols: `get_op`, `uns_getop`, `uni_getop`, `chk_dy_mo`, `mk_norm`, `unpack`, plus large constant tables for `fmovecr`/decimal support (`PIRN`, `SMAL*`, `BIG*`, `PTEN*`).
- Dependencies: external helpers `nrm_zero`, `decbin`, `round`; uses `fpsp.h` tags and command-word bits heavily.
- Integration role: sits early in the trap pipeline. It decides whether later stages should see normalized operands, packed-decimal conversions, or unchanged denormals, and updates `CMDREG1B`, `STAG`, `DTAG`, and `DY_MO_FLG` accordingly.
- Risks: opclass detection is bit-level and split across unsupported vs unimplemented paths; packed-decimal special-case handling mutates command words to prevent retraps; `mk_norm` behavior differs by trap source and opclass.
- Study notes: `mk_norm` is key: it normalizes mantissas, decides norm vs denorm, and may set underflow status for unsupported data-type flows.
