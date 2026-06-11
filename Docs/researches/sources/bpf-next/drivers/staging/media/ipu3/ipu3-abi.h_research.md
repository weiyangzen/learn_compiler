# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-abi.h

Source group: `group-003335-a5724b2b0bb0`
Grouped report: `Docs/researches/groups/group-003335-a5724b2b0bb0_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-abi.h`
Purpose: private host/firmware ABI and MMIO/register map for the IPU3 CSS stack. It extends the public UAPI types into firmware-specific DDR/XMEM layouts, per-stripe operation lists, queue/event protocols, and binary metadata.

- Important symbols: hardware constants and register offsets (`IMGU_REG_*`, `IMGU_CTRL_*`, `IMGU_IRQCTRL_*`); firmware/event enums (`imgu_abi_frame_format`, `imgu_abi_queue_id`, `imgu_abi_buffer_type`, `imgu_abi_param_class`, `imgu_abi_stage_type`); major transport structs `imgu_abi_acc_param`, `imgu_abi_sp_stage`, `imgu_abi_isp_stage`, `imgu_abi_parameter_set_info`, `imgu_abi_sp_group`, `imgu_abi_queues`, and `imgu_abi_buffer`.
- ABI layering: many structs directly embed UAPI structs from `intel-ipu3.h`, then add firmware-only fields such as stripe geometry, per-stripe variants, intra-frame accelerator operation lists, buffer addresses, reserved slabs, and output-system/scaler state. `imgu_abi_acc_param` is the main firmware-facing parameter blob and is much richer than `ipu3_uapi_acc_param`.
- Dependencies: includes `include/uapi/intel-ipu3.h` and relies on kernel helpers/macros like `BIT`, `DIV_ROUND_UP`, and `max` from the wider build environment.
- Integration role: this header is the schema that host code uses when filling memory for SP/ISP firmware. It also defines how firmware binaries describe themselves (`imgu_abi_binary_info`, blob/memory segment metadata), how queues are laid out in shared memory, and how frame descriptors are represented between host and SP.
- Risks: this file is heavily size- and offset-sensitive. Large reserved blocks and fixed arrays, notably `dpc[240832]`, indicate hard ABI slots that must match firmware expectations exactly. Many comments describe semantic meaning, but there is little self-validation in the structs themselves; mismatched enum values, queue sizes, or padding would silently corrupt host/firmware communication.
- Study notes: compare `imgu_abi_*_config` wrappers to their `ipu3_uapi_*` counterparts to find where the driver transforms public controls into firmware-ready stripe-local state. `imgu_abi_binary_info.enable` is also a useful map of which IPU pipeline blocks a firmware binary actually uses.
