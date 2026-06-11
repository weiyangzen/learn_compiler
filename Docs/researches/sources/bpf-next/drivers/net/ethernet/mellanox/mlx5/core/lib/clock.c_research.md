# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.c`
- Purpose: full PTP/HW clock implementation for mlx5, including internal/free-running timer conversion, real-time clock programming, PPS in/out, cross-timestamping, overflow maintenance, and shared-clock coordination across functions.
- Key symbols: `mlx5_clock_priv` wraps `struct mlx5_clock` with optional shared-clock mutex and owning `mdev`; `mlx5_read_time()` reads either internal or real-time registers with wrap handling and optional system timestamps; PTP ops are implemented by `mlx5_ptp_gettimex`, `mlx5_ptp_settime`, `mlx5_ptp_adjtime`, `mlx5_ptp_adjfine`, `mlx5_ptp_adjphase`, `mlx5_ptp_enable`, `mlx5_ptp_verify`, and cross-stamp helpers around `MTCTR`; PPS handling spans `mlx5_extts_configure()`, `mlx5_perout_configure()`, `mlx5_pps_event()`, and `mlx5_pps_out()`; init/teardown goes through `mlx5_init_clock()`, shared-clock registration via devcom, and load/unload EQ notifier arming.
- Dependencies/integration/risks: depends on many firmware registers (`MRTCQ`, `MTUTC`, `MTCTR`, `MTPPS`, `MTPTM`), `ptp_clock_kernel`, EQ notifications, and devcom shared-clock matching by RT clock identity. Major risks are lock/order complexity (`mutex` + `seqlock` + devcom sem), shared ownership migration across peer functions, capability-dependent behavior divergence between real-time and free-running modes, and many error paths where PTP device exists but some subfeatures do not.
