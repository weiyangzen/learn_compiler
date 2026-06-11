# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.h

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.h`
- Purpose: UMC RAS interface and topology helpers.
- Important symbols: address conversion macros (`ADDR_OF_*`, `OFFSET_IN_256B_BLOCK`), iteration macros (`LOOP_UMC_*`), EEPROM encoding flags (`UMC_CHANNEL_IDX_V2`, `UMC_NPS_SHIFT`), `struct amdgpu_umc_ras` callback table, `struct amdgpu_umc` runtime state, and public helpers for poison handling and address conversion.
- Configuration/model: `struct amdgpu_umc` captures topology (`channel_inst_num`, `umc_inst_num`, `node_inst_num`, `active_mask`), retirement granularity, channel index tables, and generation-specific callback hooks. `struct amdgpu_umc_ras` is the main per-IP specialization surface.
- Dependencies: `amdgpu_ras.h`, `amdgpu_mca.h`, and TA/PSP address-query types used by function pointers.
- Integration role: internal contract between generic UMC RAS logic and per-generation UMC implementations. The callback table lets newer hardware plug in error-count querying, MCA parsing, PA/MCA translation, and flip-bit derivation without changing generic code.
- Risks: macro-based iteration assumes an `adev` variable in scope; EEPROM field reuse (`retired_page` carrying channel/NPS metadata) is compact but fragile and format-sensitive.
- Study notes: understand this header before reading generation-specific `umc_v*` code; it defines what generic UMC expects hardware-specific backends to supply.
