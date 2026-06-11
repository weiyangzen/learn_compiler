# Research: sources/bpf-next/arch/arm64/kernel/probes/decode-insn.h

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/decode-insn.h`
Purpose: shared probe-decode interface. Important symbols: `MAX_ATOMIC_CONTEXT_SIZE`, `enum probe_insn`, and prototypes for `arm_probe_decode_insn()` / `arm_kprobe_decode_insn()`. Integration: small contract between decoder and kprobe/uprobe code. Study note: the 128-byte exclusive-sequence guidance is encoded as a hard search bound here.
