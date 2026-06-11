# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.h

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.h`
- Purpose: public interrupt/IGU/CAU/status-block interface and register-field definitions used outside `qed_int.c`.
- Important symbols: IGU PF/VF config bit defines, `enum igu_ctrl_cmd`, `struct igu_ctrl_reg`, `enum qed_coalescing_fsm`, status-block APIs, IGU discovery/reset APIs, callback registration APIs, `struct qed_igu_block`, `struct qed_igu_info`, `QED_SP_SB_ID`, `QED_SB_INVALID_IDX`, `QED_MAPPING_MEMORY_SIZE`.
- Configuration/constants: coalescing defaults and timer-res defaults, status flags for IGU block ownership (`FREE`, `VALID`, `PF`, `DSB`).
- Dependencies: includes `qed.h`; uses types such as `struct cau_sb_entry`, `struct qed_sb_info`, and `enum qed_int_mode`.
- Integration role: interface contract for protocols and core bring-up code to allocate SBs, register slowpath completions, inspect debug state, and configure interrupt delivery.
- Risks: several APIs assume PF-only semantics but expose no compile-time restriction; caller must know when hardware is initialized versus runtime-array phase.
- Study notes: pair this header with `qed_int.c` to understand which APIs are safe during init versus live operation.
