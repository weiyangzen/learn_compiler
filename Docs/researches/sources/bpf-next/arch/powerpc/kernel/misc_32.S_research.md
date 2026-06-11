# Research: sources/bpf-next/arch/powerpc/kernel/misc_32.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/misc_32.S`
Purpose: 32-bit PowerPC assembly miscellany: GOT relocation, CPU setup callback trampoline, old cpufreq helpers, page copy, arithmetic helpers, and SMP secondary resume.

Important symbols/configuration: `reloc_got2` adjusts `.got2` during relocation; `call_setup_cpu` invokes `cur_cpu_spec->setup`; `copy_page` is an optimized cache-aware page copy using `dcbt/dcbz`; `__ashrdi3/__ashldi3/__lshrdi3`, `__cmpdi2/__ucmpdi2`, and `__bswapdi2` provide compiler runtime support; optional PMac cpufreq helpers manipulate HID registers.

Dependencies/integration: used by early boot, compiler-generated runtime calls, and some platform power-management code; relies heavily on cache geometry macros and CPU feature fixups.

Risks: `copy_page` assumes cacheable aligned destinations and exact cache-line constants; cpufreq helpers directly touch HID/nap-save state; these are foundational assembly utilities, so ABI or cache-geometry mistakes would be broad-impact.

Study notes: most of the file is runtime support rather than kernel policy; `copy_page` and relocation helpers are the highest-signal pieces.
