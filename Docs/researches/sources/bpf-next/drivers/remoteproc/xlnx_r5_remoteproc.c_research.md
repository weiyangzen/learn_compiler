# Research: sources/bpf-next/drivers/remoteproc/xlnx_r5_remoteproc.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/remoteproc/xlnx_r5_remoteproc.c`
- Purpose: Xilinx/ZynqMP/Versal R5 remoteproc cluster driver. It handles split/lockstep RPU modes, TCM/SRAM carveouts, mailbox/IPI signaling, and attach-to-preloaded-firmware flow.
- Important symbols: `enum zynqmp_r5_cluster_mode`, `struct mem_bank_data`, `struct zynqmp_r5_core`, `struct zynqmp_r5_cluster`, mailbox helpers (`zynqmp_r5_setup_mbox`, RX callback, kick path), TCM/reserved-memory setup (`add_tcm_banks`, `add_mem_regions_carveout`, `add_sram_carveouts`), and remoteproc ops including attach/detach plus ELF parsing.
- Dependencies/config: uses ZynqMP firmware PM APIs (`zynqmp_pm_*`), mailbox/IPI framework, reserved-memory DT entries, `power-domains`, optional `sram`, optional `xlnx,cluster-mode` and `xlnx,tcm-mode`. Older DTs are supported via hardcoded TCM bank tables.
- Integration role: per child core, it allocates a standalone `rproc`, optionally marks it `RPROC_DETACHED` if a resource table is already present in memory, then cluster init configures RPU mode and TCM layout via firmware. Monitoring IPC relies on scanning all registered notify IDs after mailbox IRQ.
- Risks/study notes: the driver mixes modern DT-driven discovery with compatibility hardcoding. `zynqmp_r5_get_rsc_table_va()` maps a metadata structure from reserved memory and trusts remote-filled addresses after only magic/version checks. Lockstep mode ignores the second DT child if present. TCM power-domain acquisition/release is central to correctness and is split across prepare/unprepare.
