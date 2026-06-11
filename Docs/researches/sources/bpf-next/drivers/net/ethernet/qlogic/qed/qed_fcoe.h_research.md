# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_fcoe.h

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_fcoe.h`
- Purpose: FCoE module interface and compile-time feature gate.
- Important symbols/configuration:
  - `struct qed_fcoe_info` contains the free-list and spinlock used by `qed_fcoe.c`.
  - Public hooks: `qed_fcoe_alloc()`, `qed_fcoe_setup()`, `qed_fcoe_free()`, `qed_get_protocol_stats_fcoe()`.
  - `#if IS_ENABLED(CONFIG_QED_FCOE)` provides real declarations; otherwise inline stubs return `-EINVAL` or no-op.
- Dependencies:
  - Includes `qed.h`, HSI/MCP/SP headers, `linux/qed/qed_fcoe_if.h`, and kernel list/spinlock/slab support.
- Integration role:
  - Lets common device code call protocol setup/free/stats without scattering `#ifdef` logic across the driver.
  - Defines the protocol-private per-`hwfn` state shape used by allocation/setup logic.
- Risks:
  - Stubbed-out behavior means callers must tolerate `-EINVAL` or empty stats when FCoE is not built.
- Study notes:
  - This header is the compile-time seam between generic `qed` resource management and optional FCoE protocol support.
