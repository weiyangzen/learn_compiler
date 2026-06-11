# Research: sources/bpf-next/drivers/ufs/host/ufs-qcom.h

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-qcom.h`
- Purpose: Qualcomm UFS private header defining vendor registers, bitfields, MCQ offsets, EOM constants, ICE allocator parameters, host private structs, and small inline helpers.
- Important symbols/config: `struct ufs_qcom_host`, `struct ufs_qcom_drvdata`, `struct ufs_hw_version`; register enums like `REG_UFS_CFG*`, `UFS_MEM_ICE_CFG`; MCQ constants such as `UFS_QCOM_MCQ_CONFIG_OFFSET`; EOM table `sw_rx_fom_eom_coords_g6`.
- Dependencies: includes reset/ICE/UFS core headers and expects many UFS attribute IDs and helper macros from `ufshcd`/`unipro`.
- Integration role: shared contract between `ufs-qcom.c` and the rest of the UFS stack; inline helpers `ufs_qcom_get_controller_revision()`, `ufs_qcom_assert_reset()`, and `ufs_qcom_deassert_reset()` encapsulate register-level behavior.
- Risks: header hardcodes many magic register values and timing-related constants; the local `ceil()` macro is generic and could collide conceptually with other helpers; MCQ offsets assume a specific Qualcomm layout.
- Study notes: read this first when mapping `ufs-qcom.c` register accesses and HW-version branches.
