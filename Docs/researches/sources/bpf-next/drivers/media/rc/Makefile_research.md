# Research: sources/bpf-next/drivers/media/rc/Makefile

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/Makefile`
- Purpose: build manifest for rc-core, decoders, and device drivers.
- Important symbols: `rc-core-y`, optional `lirc_dev.o`, `bpf-lirc.o`, and per-driver `obj-$(CONFIG_...)` mappings.
- Dependencies: mirrors Kconfig precisely; `img-ir/` is built as a subdirectory object.
- Integration role: composes rc-core from common objects, then layers protocol decoders and hardware drivers as separate modules/objects.
- Risks: ordering comments matter for maintainability only; build composition is straightforward.
- Study notes: `bpf-lirc.o` is linked into `rc-core.o` only under `CONFIG_BPF_LIRC_MODE2`, not as a standalone module.
