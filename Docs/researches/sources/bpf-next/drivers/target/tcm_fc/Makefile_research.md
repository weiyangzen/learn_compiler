# Research: sources/bpf-next/drivers/target/tcm_fc/Makefile

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/Makefile`
- Purpose: build recipe for the FC target fabric.
- Important symbols/config: links `tfc_cmd.o`, `tfc_conf.o`, `tfc_io.o`, `tfc_sess.o` into `tcm_fc.o` when `CONFIG_TCM_FC` is enabled.
- Dependencies: mirrors the module decomposition into command handling, configfs/fabric registration, I/O, and session management.
- Integration role: reveals the internal source split of the FC target implementation.
- Risks: none in logic; useful for locating responsibility boundaries.
- Study notes: the four object files map cleanly to protocol ingress, configfs, data path, and PRLI/session lifecycle.
