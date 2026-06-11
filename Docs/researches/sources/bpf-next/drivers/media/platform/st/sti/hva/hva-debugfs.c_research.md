# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-debugfs.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-debugfs.c`
- Purpose: debugfs reporting for HVA device, contexts, and performance metrics.
- Important symbols: `format_ctx()`, perf helpers `hva_dbg_perf_begin/end/compute`, debugfs show callbacks (`device_show`, `encoders_show`, `last_show`, `regs_show`, `ctx_show`), and create/remove helpers.
- Dependencies: debugfs/seq_file, V4L2 control menu helpers, `hva.h`, `hva-hw.h`.
- Integration role: exposes runtime introspection for encoder instances and device registers, and snapshots the last closed context into `hva->dbg.last_ctx`.
- Risks: `memcpy(&hva->dbg.last_ctx, ctx, sizeof(*ctx))` copies live pointers/embedded structs by value for diagnostics only; reported averages depend on correct begin/end pairing.
- Study notes: useful for understanding which control knobs the encoder cares about: bitrate mode, GOP, aspect, entropy, CPB size, QP bounds, PAR, and SEI frame packing.
