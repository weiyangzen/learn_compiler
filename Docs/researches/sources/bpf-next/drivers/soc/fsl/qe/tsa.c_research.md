# Research: sources/bpf-next/drivers/soc/fsl/qe/tsa.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/tsa.c`
- Purpose: TSA routing driver that parses DT TDM topology, programs SI RAM route tables and SI mode/global mode registers, manages clocks, and exports TSA serial handles for consumers like QMC.
- Important symbols/config: `struct tsa`, `struct tsa_tdm`, `struct tsa_serial_info`; CPM1/QE dual layouts for SI RAM entries and SIMODE/SIGMR/SIGLMRH; route parsing from `fsl,rx-ts-routes` and `fsl,tx-ts-routes`; serial metadata accumulates frame-sync rate, bit rate, and slot counts.
- Dependencies/integration: integrates with DT bindings for CPM1/QE serial IDs, clock framework, QE UCC mux helper `ucc_set_qe_mux_tsa()`, and consumer APIs in `tsa.h`. Probe initializes SI RAM, parses TDM children, enables clocks, then programs hardware.
- Risks/study notes: cleanup paths look suspicious: in both error unwind and `tsa_remove()`, `l1tsync_clk` cleanup disables/puts `l1rsync_clk`, and `l1tclk_clk` cleanup disables/puts `l1rclk_clk`, likely a copy/paste bug causing leaks and wrong clock shutdown. Route parsing increments `nb_{rx,tx}_ts` cumulatively; duplicated serial IDs across TDMs are supported only insofar as hardware/consumer expectations allow.
