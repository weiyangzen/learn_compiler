# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.h

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.h`
- Purpose: public declarations and constants for the low-level HW/PTT/DMAE interface exposed by `qed_hw.c`.
- Important symbols: `enum reserved_ptts`, DMAE command enums/constants, PTT accessors, memcpy helpers, pretend helpers, `qed_vfid_to_concrete`, `qed_dmae_info_alloc/free`, `union qed_qm_pq_params`, `qed_init_fw_data`, `qed_dmae_sanity`, `qed_hw_err_notify`.
- Configuration/constants: `DMAE_CMD_SIZE`, `DMAE_CMD_SIZE_TO_FILL`, `DMAE_MAX_CLIENTS`, `QED_HW_ERR_MAX_STR_SIZE`. These values shape command-buffer layout and error-reporting behavior across the driver.
- Dependencies: includes `qed.h` and `qed_dev_api.h`, so prototypes depend on core driver types like `qed_hwfn`, `qed_dev`, and `enum qed_hw_err_type`.
- Integration role: boundary header between core hardware access and higher-level subsystems such as firmware init, interrupts, and protocol offload code.
- Risks: comments and actual behavior diverge in a few places (`qed_rd` comment says “Return: Void”); consumers must respect required contexts even when the header does not express them, especially for sleepability and PTT ownership.
- Study notes: this file is best read as the contract for `qed_hw.c`; pair each declaration with its implementation to understand expected call patterns and lifetime rules.
