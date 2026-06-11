# Research: sources/bpf-next/sound/core/seq/seq_compat.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq_compat.c`
- Purpose: 32-bit compat ioctl layer for sequencer port-info operations, included from `seq.c`.
- Important symbols: packed-ish mirror `snd_seq_port_info32`, helper `snd_seq_call_port_info_ioctl()`, compat dispatcher `snd_seq_ioctl_compat()`.
- ABI role: forwards most commands unchanged, but rewrites port-info ioctls because `kernel` pointer and layout differ between 32-bit userspace and native kernel.
- Dependencies/integration: calls `snd_seq_kernel_client_ctl()` with native structures after manual field translation.
- Risks: relies on matching field prefixes between compat and native structs when bulk-copying. `kernel` is forcibly nulled, so compat user space cannot pass kernel callbacks, which is intentional.
- Study notes: UMP-specific client-info ioctls are forwarded directly, unlike port-info ioctls.
