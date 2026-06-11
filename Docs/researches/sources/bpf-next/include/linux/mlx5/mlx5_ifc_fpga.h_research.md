# Research: sources/bpf-next/include/linux/mlx5/mlx5_ifc_fpga.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/mlx5_ifc_fpga.h`
- Purpose: layout header for MLX5 FPGA-related firmware/register interface objects. The `*_bits` structs are PRM-style bitfield maps, not normal C data models.
- Important symbols: `mlx5_ifc_fpga_cap_bits`, nested `mlx5_ifc_fpga_shell_caps_bits`, `mlx5_ifc_fpga_ctrl_bits`, `mlx5_ifc_fpga_access_reg_bits`, `mlx5_ifc_fpga_qpc_bits`, and the create/modify/query/destroy QP command in/out structs.
- Configuration/ABI details: all fields are width-encoded `u8` arrays, so offsets and reserved regions are part of the ABI. `MLX5_FPGA_ACCESS_REG_SIZE_MAX` caps register payloads at 64 bytes. `data[0][0x8]` is a flexible trailing payload.
- Dependencies: relies on MLX5 command packing/unpacking conventions defined elsewhere, plus kernel integer types. It is clearly meant to be consumed by `MLX5_GET/SET`-style macros rather than direct field access.
- Integration role: defines firmware-visible contracts for FPGA capability discovery, control operations (`LOAD`, `RESET`, `FLASH_SELECT`, sandbox controls), FPGA register access, FPGA QP lifecycle, QP counters, and async error/QP error events.
- Risks: any change to field widths, reserved gaps, or enum values breaks hardware/firmware compatibility. The header exposes only one FPGA QP service type (`RC`), so consumers must not assume broader transport coverage. Address and counter fields are wide and layout-sensitive.
- Study notes: read this together with MLX5 command builders/parsers. The command structs mirror standard mailbox input/output framing, while `field_select` in modify-QP likely controls partial updates and deserves attention in call sites.
