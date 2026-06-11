# Research: sources/bpf-next/drivers/media/rc/img-ir/Kconfig

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/Kconfig`
- Purpose: configuration menu for the ImgTec IR decoder core plus raw/hardware decode modes and per-protocol hardware decoders.
- Important symbols: `IR_IMG`, `IR_IMG_RAW`, `IR_IMG_HW`, and protocol toggles like `IR_IMG_NEC`, `IR_IMG_RC6`.
- Dependencies: `IR_IMG` depends on `RC_CORE` and `MIPS || COMPILE_TEST`; `IR_IMG_HW` is auto-selected unless raw-only is requested.
- Integration role: allows building the common ImgTec core with either raw edge forwarding, hardware decode, or both, plus selected protocol modules.
- Risks: raw mode is explicitly less reliable because timestamps are absent; hardware wake support exists only with hardware decode.
- Study notes: the Kconfig structure mirrors the split in the source tree between core setup and mode/protocol-specific handlers.
