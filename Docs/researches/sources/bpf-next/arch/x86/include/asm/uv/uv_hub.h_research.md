# Research: sources/bpf-next/arch/x86/include/asm/uv/uv_hub.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uv/uv_hub.h`
Purpose: main SGI/HPE UV hub architecture header: address translation, per-hub/per-CPU topology state, MMR accessors, blade/pnode/socket conversions, and NMI support structures.

Important symbols/configuration: only active on `CONFIG_X86_64`. Key data structures are `struct uv_hub_info_s`, `struct uv_cpu_info_s`, `struct uv_gam_range_s`, `union uvh_apicid`, `struct uv_hub_nmi_s`, and `struct uv_cpu_nmi_s`. It defines UV generation tests (`is_uv2_hub()`, `is_uv4a_hub()`, etc.), address-conversion helpers (`uv_soc_phys_ram_to_gpa`, `uv_gpa_to_soc_phys_ram`, `uv_gpa_to_pnode`), MMR accessors for local/global 32/64-bit spaces, and numerous blade/node/cpu mapping helpers.

Dependencies/integration: depends on NUMA, percpu, IO/MMIO, IRQ vectors, IO APIC, UV BIOS data, and UV MMR definitions. This header is central to the UV platform’s runtime memory/topology/MMR model.

Risks/study notes: many helpers assume correctly initialized per-hub tables and will `BUG()` if a GAM range lookup fails. Address translation differs depending on `m_val`, remap settings, and hub generation, so reading these helpers carefully is necessary before reasoning about UV physical/global address semantics. The amount of inline platform logic here means subtle field corruption would have wide blast radius.
