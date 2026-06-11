# Research: sources/bpf-next/include/linux/set_memory.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/set_memory.h`
- Purpose: architecture abstraction for changing page permissions, direct-map validity, x86 MCE nospec state, and memory-encryption state.
- Important symbols: `set_memory_ro/rw/x/nx()`, composite `set_memory_rox()`, direct-map helpers, `set_mce_nospec()/clear_mce_nospec()`, and `set_memory_encrypted()/decrypted()`.
- Configuration/dependencies: most functionality is gated by `CONFIG_ARCH_HAS_SET_MEMORY`, `CONFIG_ARCH_HAS_SET_DIRECT_MAP`, `CONFIG_X86_64`, and `CONFIG_ARCH_HAS_MEM_ENCRYPT`; otherwise no-op stubs are provided.
- Integration role: callers can use a uniform API without scattering arch ifdefs; architectures override via `<asm/set_memory.h>`.
- Risks: many helpers silently succeed with stubbed `0` returns on unsupported architectures, so callers must understand when operations are real versus compatibility no-ops.
- Study notes: `can_set_direct_map()` is a second-level capability check even when direct-map support exists, reflecting boot-time disable paths.
