# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler.h`

- Purpose: embedded trap-handler binaries for multiple GPU generations, stored as `static const uint32_t` arrays such as `cwsr_trap_gfx8_hex`, `cwsr_trap_gfx9_hex`, `cwsr_trap_nv1x_hex`, `cwsr_trap_arcturus_hex`, `cwsr_trap_aldebaran_hex`, `cwsr_trap_gfx10_hex`, `cwsr_trap_gfx11_hex`, `cwsr_trap_gfx12_hex`, and stepping-specific variants like `gfx9_4_3`, `gfx9_5_0`, `gfx12_1_0`.
- Important symbols: the array names encode target GPU ISA/family; payloads are raw machine-code dwords rather than C logic.
- Dependencies: no functional code in this header, but it is tightly coupled to GPU ISA, trap semantics, and any code that uploads/selects the right handler blob elsewhere in KFD.
- Integration role: this is binary/firmware-adjacent content. It likely forms the actual trap/CWSR program image used at runtime, so it is ABI-critical despite being “just” a header.
- Risks: extremely opaque review surface; correctness, security, and compatibility depend on exact dword contents; generation misselection would be catastrophic; even formatting changes can be risky if consumers assume exact lengths/order.
- Study notes: treat this file as a table of prebuilt binaries, not source-level logic. The main research value is mapping which GPU families have distinct trap-handler payloads and recognizing that KFD ships these handlers inline rather than generating them from visible source here.
