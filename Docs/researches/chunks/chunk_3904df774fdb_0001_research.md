# Chunk Research: chunk_3904df774fdb_0001

Source: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
Line range: 1-3707

## Scope And Role

This chunk is the opening data-definition region for the AMDGPU GFX v10 hardware IP implementation. It declares firmware dependencies, local register address aliases, static register dump lists, many ASIC-specific golden register tables, two shared configuration macros, and forward declarations for later functions. Almost all executable behavior is deferred to later chunks; the visible runtime effect here is through static data consumed by initialization, diagnostics, register dumps, and ASIC-specific setup code that appears after line 3707.

## APIs And Symbols

- Firmware module declarations cover CE, PFP, ME, MEC, MEC2, and RLC firmware for Navi10, Navi12, Navi14, Sienna Cichlid, Navy Flounder, Vangogh, Dimgrey Cavefish, Beige Goby, Yellow Carp, Cyan Skillfish, GC 10.3.6, and GC 10.3.7 families. These `MODULE_FIRMWARE()` entries expose required firmware names to the kernel firmware loader and packaging tools.
- Local register constants define missing or ASIC-specific GC/SMUIO register offsets and masks, including Sienna Cichlid/Vangogh/Cyan Skillfish/GC 10.3.6 variants, hypervisor CP microcode access registers, PSP debug override bits, shader-array disable masks, and power/throttle/spare interrupt registers.
- `gc_reg_list_10_1[]` lists core GC diagnostic registers such as GRBM status, CP stalled/busy/status/error registers, ring buffer pointers, IB state, UTCL/protection-fault status, RLC state, CP header dump, and per-SE status registers.
- `gc_cp_reg_list_10[]` lists compute HQD register state plus repeated `mmCP_MEC_ME1_HEADER_DUMP` entries, likely for sequential reads of a header dump window in later dump loops.
- `gc_gfx_queue_reg_list_10[]` lists graphics HQD/MQD/ring write-pointer state plus repeated CE/PFP/ME header dump entries for graphics queue diagnostics.
- `golden_settings_gc_*[]` tables are `struct soc15_reg_golden` arrays holding masked register writes for different GC versions and ASIC variants. Empty placeholder tables are present for some bring-up paths.
- `DEFAULT_SH_MEM_CONFIG` defines the default shader memory configuration: 64-bit addressing, unaligned access, retry-all mode, and initial instruction prefetch value `3`.
- `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` is a temporary hard-coded GB address config golden value with a TODO noting the official golden setting is pending.
- Forward declarations at lines 3677-3707 introduce later local functions for ring/IRQ/GDS/RLC/MQD setup, CU/WGP info, clock counter reads, SE/SH selection, RLC autoload, ring metadata emission, disabled SA/PBB/power brake handling, TLB invalidation, SPM VMID update, power gating, and the start of `gfx10_kiq_set_resources()`.

## Control Flow

No complete executable function body is contained in lines 1-3707. Control flow is table-driven and deferred:

- Kernel module load and firmware lookup use the `MODULE_FIRMWARE()` declarations indirectly through the module metadata.
- Later initialization code selects one or more golden setting arrays according to `adev->ip_versions[GC_HWIP][0]` and ASIC type, then applies each entry as a masked register write.
- Later SPM initialization uses the RLC SPM golden tables, which include ordered writes to `mmGRBM_GFX_INDEX` around indirect RLC SPM address/data registers. The order is semantically significant because it selects shader engine or broadcast scope before programming SPM delays/skews.
- Later diagnostic allocation and dump code uses the three `amdgpu_hwip_reg_entry` arrays to size buffers, print symbolic register names, and read register offsets. Repeated header-dump entries appear intentional because the consumers can read the same register repeatedly to drain sequential dump state.
- The chunk ends at line 3707 with only the signature of `gfx10_kiq_set_resources()`. Its body starts on line 3708 and belongs to the next chunk, so the first real local command-emission control flow is cross-chunk.

## State And Data

- Persistent static state is limited to read-only arrays and macros. There are no mutable file-scope variables in this chunk.
- The register lists model snapshot/debug state for GC, compute queues, and graphics queues. Later code treats these arrays as authoritative counts via `ARRAY_SIZE()`, so additions or deletions affect memory allocation and diagnostic iteration.
- The golden tables encode hardware state programming for clock gating, steering, cache, shader, tiling, performance counter, binner, RLC SPM, and protection/control registers. Masks and values determine which register bits are modified during initialization.
- Several RLC SPM tables repeatedly write `mmGRBM_GFX_INDEX` before SPM address/data operations, indicating implicit hardware state in the selected SE/SH broadcast target.
- Empty golden tables such as `golden_settings_gc_10_0_nv10[]`, `golden_settings_gc_10_1_nv14[]`, `golden_settings_gc_10_1_2_nv12[]`, and `golden_settings_gc_10_3_sienna_cichlid[]` preserve per-ASIC selection hooks even when no entries are currently applied.
- `DEFAULT_SH_MEM_CONFIG` and `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` are not state themselves, but later writes use them to program hardware register state.

## Dependencies

- Linux headers provide delay, kernel, firmware, module, and PCI support.
- AMDGPU internal headers provide device/ring/GFX/PSP structures, SOC15 register helpers, ASIC identifiers, register offsets/masks, firmware structures, cleaner shader data, and NBIO declarations.
- Register table macros depend on `SOC15_REG_ENTRY_STR` and `SOC15_REG_GOLDEN_VALUE`; consumers depend on `SOC15_REG_ENTRY_OFFSET`, `ARRAY_SIZE`, and SOC15 read/write helpers in later code.
- Register names and bit shifts/masks are mostly generated headers under `gc/`, `smuio/`, and `ivsrcid/gfx/`, with local overrides for addresses or masks not supplied by those headers.
- Forward declarations depend on `struct amdgpu_device`, `struct amdgpu_ring`, `struct amdgpu_ip_block`, `struct amdgpu_cu_info`, kernel integer typedefs, and AMD power-gating enums from included headers.

## Visible Cross-Chunk Consumers

Search results outside this chunk show these later consumers:

- RLC SPM golden tables are consumed by `gfx_v10_0_init_spm_golden_registers()` after line 3892.
- Main golden setting tables are consumed by `gfx_v10_0_init_golden_registers()` after line 3915.
- `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` is consumed later during GPU early initialization or address config setup.
- `gc_reg_list_10_1[]`, `gc_cp_reg_list_10[]`, and `gc_gfx_queue_reg_list_10[]` are consumed by later IP dump allocation, register dump printing, and register capture paths.
- `DEFAULT_SH_MEM_CONFIG` is consumed later by compute/GDS or constants initialization paths that write `mmSH_MEM_CONFIG`.
- All forward declarations in lines 3677-3707 require definitions in later chunks; this chunk only establishes prototypes.

## Risks And Edge Cases

- Hardware bring-up data is brittle: a wrong mask/value in a golden table can cause hangs, broken clock gating, bad steering, incorrect cache behavior, or performance/debug regressions. Comments explicitly note GPU hang fixes tied to `mmLDS_CONFIG` entries for Navy Flounder and Vangogh.
- Ordered RLC SPM writes are easy to break if sorted or deduplicated mechanically; repeated `mmGRBM_GFX_INDEX` writes and repeated indirect address/data writes encode hardware sequencing.
- Repeated header dump entries in diagnostic arrays may look redundant but likely rely on register side effects or indexed dump windows. Deduplicating them would reduce captured diagnostic data.
- Empty placeholder golden tables can hide missing bring-up programming if later ASIC-selection code assumes a non-empty array is sufficient coverage.
- Local register aliases for Sienna Cichlid, Vangogh, Cyan Skillfish, and GC 10.3.x bypass generated headers; incorrect offsets or base indices would silently target wrong registers.
- The TODO around `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` marks an unresolved hardware-setting source of truth. Later code using this value inherits that uncertainty.
- The chunk boundary cuts `gfx10_kiq_set_resources()` between signature and body. Any per-file merge must reconcile the function body from the next chunk before summarizing KIQ packet emission behavior.

## Unresolved Cross-Chunk References

- Definitions and call sites for all forward-declared functions at lines 3677-3707 are outside this chunk.
- The exact ASIC switch logic that chooses each golden table is outside this chunk.
- The firmware loading path that maps `MODULE_FIRMWARE()` names to `adev->gfx.*_fw` blobs is outside this chunk.
- The semantics of `SOC15_REG_GOLDEN_VALUE`, `SOC15_REG_ENTRY_STR`, register read/write helpers, and packet emission helpers come from included headers and later code, not this chunk.
- The body of `gfx10_kiq_set_resources()` starts at line 3708, immediately after the requested range.
