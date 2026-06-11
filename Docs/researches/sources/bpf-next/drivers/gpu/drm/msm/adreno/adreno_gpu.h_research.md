# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.h`
Purpose: common Adreno type/macro header defining GPU families, quirks, firmware slots, identification helpers, ring packet emitters, VM constants, and the `struct adreno_gpu` contract used by all generation-specific drivers.

Important symbols/configuration:
- `enum adreno_family` encodes generation/sub-generation grouping used throughout feature gating.
- `struct adreno_info` is the per-SKU descriptor: chip IDs, family, firmware names, GMEM size, quirks, zap firmware, inactivity period, speedbins, and optional a6xx metadata.
- `struct adreno_gpu_funcs` is the per-generation vtable layered on top of `msm_gpu_funcs`.
- Packet helpers `OUT_PKT0/2/3/4/7`, `PKT4`, `PKT7`, and `PM4_PARITY()` define ring encoding rules.
- Many `adreno_is_*()` inline helpers are hardcoded against `revn` or `chip_ids[0]`.
- `ADRENO_VM_START` intentionally pushes GPU VAs above 32-bit space.

Dependencies/integration:
- Includes PM4/register XML headers, UBWC config types, and MSM GPU core definitions.
- Serves as the ABI between common code in `adreno_gpu.c` and generation-specific source files.

Risks:
- `ADRENO_PROTECT_RDONLY` appears malformed: it lacks the `|` after `(1 << 29)`, so the macro text is syntactically suspicious and should be treated as a likely bug in this snapshot.
- Some identification helpers key only off `chip_ids[0]`, which assumes the first table entry is canonical.
- Header exposes many SoC-specific hardcoded IDs; maintenance risk is high when new derivatives arrive.

Study notes:
- `struct adreno_gpu` fields worth tracking are `info`, `funcs`, `fwloc`, `fw[]`, `ubwc_config`, `gmu_is_wrapper`, and `fault_coredump_done`.
- The packet emitters and `get_wptr()` are the minimum needed to follow command stream construction in later files.
