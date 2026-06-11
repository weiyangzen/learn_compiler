# Research: sources/bpf-next/sound/soc/sof/intel/hda-common-ops.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-common-ops.c`
- Purpose: defines the shared `snd_sof_dsp_ops` template for Skylake-and-newer generic HDA platforms.
- Important symbols: exported constant `sof_hda_common_ops` containing probe/remove, mailbox/block IO, machine registration, debug dump, PCM stream operations, firmware loading, manifest parsing, trace hooks, IPC client registration, PM ops, and default DAI array `skl_dai`.
- Dependencies: every field points at helpers implemented elsewhere in the Intel SOF HDA subtree, especially `hda-dsp.c`, `hda-ipc.c`, and `hda-dai.c`.
- Integration role: platform-specific files like `apl.c` and `cnl.c` clone this table and patch only the transport/platform deltas, which makes it the behavioral baseline for HDA platforms.
- Risks/study notes: because platform files often `memcpy()` this table into mutable globals, understanding overrides requires reading both this base table and the per-platform init function.
