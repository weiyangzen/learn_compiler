# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.h

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.h`
- **Purpose/integration:** Compile-time gate and shared definition point for the FPGA subsystem. Under `CONFIG_MLX5_FPGA` it defines `struct mlx5_fpga_device`, log macros, and lifecycle prototypes; otherwise it provides no-op inline stubs.
- **Key symbols/deps:** `struct mlx5_fpga_device` holds notifier blocks, state lock/status, last image selectors, and connection resources (`pdn`, `mkey`, `uar`). Log macros prefix messages with function/line/pid and route through core driver logging.
- **Risks/study notes:** The stubbed `#else` path means all callers must tolerate FPGA APIs compiling away; `state` here is shared with async event handling, so the lock contract in `core.c` matters.
