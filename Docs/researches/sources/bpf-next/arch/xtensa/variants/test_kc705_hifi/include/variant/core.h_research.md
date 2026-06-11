# Research: sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/core.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/core.h`
Auto-generated Xtensa variant configuration header for the `test_kc705_hifi` core. It is the compile-time hardware contract for HAL, low-level kernel code, exception/interrupt setup, cache/TLB logic, and ABI-sensitive assembly.

Important symbols:
- ISA/features: `XCHAL_HAVE_WINDOWED=1`, `XCHAL_HAVE_DEBUG=1`, `XCHAL_HAVE_LOOPS=1`, `XCHAL_HAVE_THREADPTR=1`, `XCHAL_HAVE_BOOLEANS=1`, `XCHAL_HAVE_CP=1`, `XCHAL_HAVE_MAC16=1`, `XCHAL_HAVE_HIFI3=1`.
- Core identity/versioning: `XCHAL_CORE_ID`, `XCHAL_BUILD_UNIQUE_ID`, `XCHAL_HW_CONFIGID{0,1}`, `XCHAL_HW_VERSION_*`.
- Cache/MMU: 16 KiB I/D cache, 4-way, line-lockable, `XCHAL_HAVE_TLBS=1`, `XCHAL_HAVE_PTP_MMU=1`, spanning way enabled.
- Interrupt/vector layout: 22 interrupts, 3 timers, NMI present, explicit `XCHAL_INTn_LEVEL/TYPE`, external interrupt mappings, XEA2 vector addresses and offsets.

Dependencies/integration:
- Consumed indirectly via `<xtensa/config/core.h>` and other Xtensa HAL/kernel code.
- Depends on symbolic interrupt-type constants such as `XTHAL_INTTYPE_*` and timer sentinel macros from broader Xtensa headers.

Risks/study notes:
- This file is ABI- and boot-critical; mismatches against actual hardware break exception vectors, interrupt routing, save/restore logic, or MMU assumptions.
- Distinguish user-visible feature flags from privileged-only definitions guarded by `XTENSA_HAL_NON_PRIVILEGED_ONLY`.
- Notable variant traits versus simpler cores: HiFi3 present, MAC16 present, richer interrupt topology, relocatable vectors, TRAX/debug/MMU enabled.
