# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c`
- Purpose: firmware/microcode utility layer. It validates blobs, prints firmware headers for debug, chooses firmware load paths, names ucode IDs, publishes sysfs version attributes, requests/releases firmware files, and copies firmware payloads into the driver BO used for PSP/SMU/direct loading.
- Important symbols: `amdgpu_ucode_validate()` only checks `fw->size` against header `size_bytes`; `amdgpu_ucode_get_load_type()` maps ASIC/load-mode policy; `amdgpu_ucode_init_single_fw()` is the key payload slicer for many header formats and `AMDGPU_UCODE_ID`s; `amdgpu_ucode_init_bo()` packs all enabled firmware pieces into `adev->firmware.fw_buf`; `amdgpu_ucode_request()` is the common firmware loader/validator.
- Dependencies: Linux firmware API, sysfs, many firmware header structs from `amdgpu_ucode.h`, and large amounts of `adev` IP-state populated elsewhere (`gfx.rlc.*`, `mes`, `psp`, `pm`, `sdma`, etc.).
- Integration role: common firmware plumbing used by per-IP init code. It abstracts over direct load vs PSP packaging, legacy filename mapping, and header-version differences so IP blocks can register firmware info in a uniform way.
- Risks: payload extraction is highly header-version/ID specific; any mismatch between blob format and switch logic can silently copy the wrong subimage. Validation is shallow: it verifies total size, not offsets/ranges of subcomponents. `amdgpu_ucode_request()` intentionally returns `-ENODEV` on request failure, which affects probe/error handling upstream.
- Study notes: the most important paths are `amdgpu_ucode_get_load_type()`, `amdgpu_ucode_request()`, and `amdgpu_ucode_init_single_fw()`. The many `*_print_*_hdr()` helpers are debug-oriented but also document the expected header layouts.
