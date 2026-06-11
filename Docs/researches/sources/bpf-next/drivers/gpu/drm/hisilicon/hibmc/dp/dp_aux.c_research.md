# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_aux.c

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_aux.c`
- Purpose: DisplayPort AUX channel implementation for Hibmc, including register-level AUX read/write packing, transfer execution, timeout/reset handling, and `drm_dp_aux` registration.
- Important symbols: `hibmc_dp_aux_reset()`, `hibmc_dp_aux_read_data()`, `hibmc_dp_aux_write_data()`, `hibmc_dp_aux_build_cmd()`, `hibmc_dp_aux_parse_xfer()`, `hibmc_dp_aux_xfer()`, `hibmc_dp_aux_init()`.
- Dependencies: MMIO accessors, `readl_poll_timeout()`, DP helper request/reply constants, register masks from `dp_reg.h`, and locking/register-write helper macros from `dp_comm.h`.
- Integration role: implements the `drm_dp_aux.transfer` callback used for DPCD/I2C-over-AUX communication and stores the initialized aux object back into `dp_dev`.
- Risks: request parsing is tightly tied to controller-specific status encoding; read/write reply handling distinguishes native versus I2C semantics and partial reads with `-EBUSY`; AUX block reset is used as recovery on timeout.
- Study notes: this file is the protocol engine between generic DRM DP helpers and controller registers; the command builder and parse path are the two key points to verify against hardware docs.
