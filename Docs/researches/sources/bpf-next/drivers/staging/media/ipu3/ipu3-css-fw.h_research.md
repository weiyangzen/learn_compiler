# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-fw.h

Source group: `group-003335-a5724b2b0bb0`
Grouped report: `Docs/researches/groups/group-003335-a5724b2b0bb0_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-fw.h`
Purpose: private definition of the firmware file format and the host-side metadata used to interpret each firmware blob.

- Important symbols: firmware path constants `IMGU_FW_NAME`, `IMGU_FW_NAME_20161208`, `IMGU_FW_NAME_IPU_20161208`; enums `imgu_fw_type` and `imgu_fw_acc_type`; offset descriptors `imgu_fw_isp_parameter`, `imgu_fw_param_memory_offsets`, `imgu_fw_config_memory_offsets`, `imgu_fw_state_memory_offsets`; binary/header structs `imgu_fw_binary_xinfo`, `imgu_fw_sp_info`, `imgu_fw_bl_info`, `imgu_fw_info`, `imgu_fw_bi_file_h`, and `imgu_fw_header`.
- Core schema idea: each firmware binary has a generic blob descriptor (`struct imgu_abi_blob_info`) plus type-specific metadata. ISP binaries carry `imgu_fw_binary_xinfo`, which wraps `imgu_abi_binary_info` and adds supported output/VF formats, blob linkage, and per-class memory-offset tables used later by `imgu_css_fw_pipeline_params()`.
- Dependencies: this header is not standalone. It assumes `u32`/`u64`, `__aligned`, `IMGU_ABI_*` constants, and `imgu_abi_*` structs are already visible from include order.
- Integration role: `ipu3-css-fw.c` parses this exact layout from the firmware blob in memory. The function prototypes at the end expose the loader and parameter-access helpers that the rest of the CSS code uses.
- Risks: include-order fragility is the main code-level hazard here, because the file provides no direct includes for the ABI/types it uses. More broadly, these structs are on-disk binary schema definitions; any drift between firmware producer and kernel consumer breaks loading even if C compilation still succeeds.
- Study notes: `imgu_fw_param_memory_offsets`, `imgu_fw_config_memory_offsets`, and `imgu_fw_state_memory_offsets` are the key bridge from firmware blob metadata to runtime parameter programming.
