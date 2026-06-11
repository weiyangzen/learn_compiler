# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.c`
Implements runtime session-driven scaling for DDR interconnect and OPP clock rate. `iris_calc_bw()` estimates decoder bandwidth from input resolution/FPS against the platform `bw_tbl_dec`; `iris_scale_clocks()` and `iris_set_clocks()` aggregate per-instance minimum frequency using `vpu_ops->calc_freq()`. Integration role is on stream start and queued-buffer paths; visible risks are that bandwidth logic is decoder-table based even for encoder sessions, FPS is hard-coded to `DEFAULT_FPS` in ICC voting, and aggregate sums assume per-instance `max_input_data_size` and `min_freq` remain current.
