# Research: sources/bpf-next/arch/x86/kernel/apic/x2apic_uv_x.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_uv_x.c`
- Purpose: x86 APIC/boot support for SGI/HPE UV systems, covering early platform identification, UV hub/hubless detection, APIC driver registration, UV BIOS table decoding, and per-hub/per-CPU topology setup.
- Important symbols/configuration: `uv_system_type`, `uv_hubbed_system`, `uv_hubless_system`, `uv_cpuid`, `uv_hub_info_node0`, `apic_x2apic_uv_x`, `uv_system_init()`, `uv_acpi_madt_oem_check()`, `decode_uv_systab()`, `build_socket_tables()`, `build_uv_gr_table()`, `map_gru_high()/map_mmr_high()/map_mmioh_high()`, early param `uv_memblksize`.
- Dependencies: ACPI MADT OEM IDs, UV BIOS/MMR accessors (`uv_read_local_mmr`, `uv_bios_*`), UV systab structures, x86 APIC callbacks, NUMA/APIC mapping arrays, PCI VGA redirection hook, procfs. Many code paths are gated by UV generation-specific MMR macros and `is_uv()` checks.
- Integration role: plugs into generic x86 APIC selection via `apic_driver(apic_x2apic_uv_x)`, sets `x86_platform` hooks (`is_untracked_pat_range`, `nmi_init`), populates exported UV topology state used by other UV code, and installs hub/hubless procfs compatibility nodes.
- Risks: heavy early-boot global state; many hardware-generation branches; silent fallback on missing/old UVsystab; hotplug explicitly unsupported in comments; memory mapping logic depends on BIOS/MMR correctness; deprecated procfs remains exposed for compatibility.
- Study notes: follow initialization in order `uv_acpi_madt_oem_check()` → `uv_set_system_type()` → `uv_system_init_hub()/hubless()`. The core dataflow is “BIOS/UVsystab/MMRs -> socket/pnode/gr tables -> `uv_hub_info`/per-CPU bindings -> APIC/MMIO mappings”.
