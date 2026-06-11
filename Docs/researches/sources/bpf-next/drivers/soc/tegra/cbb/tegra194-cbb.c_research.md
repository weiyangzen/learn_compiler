# Research: sources/bpf-next/drivers/soc/tegra/cbb/tegra194-cbb.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/cbb/tegra194-cbb.c`
- Purpose/integration: Tegra194-generation CBB error decoder; probes multiple NOC types, enables error logging/interrupts, decodes ErrLogger registers into human-readable route/aperture/initiator data, and optionally BUG/WARNs for in-band CCPLEX-originated faults.
- Key details/risks: The file is dominated by SoC data tables (`*_routeid_*`, `*_apert_lookup`) and decode helpers (`*_parse_routeid`, `*_parse_userbits`, `print_errlog*`, `tegra194_cbb_err_isr()`); probe also optionally maps AXI2APB bridges from `nvidia,axi2apb` for finer SLV error diagnostics. Visible risks include extremely table-heavy/manual maintenance, a likely decode bug where `clusternoc_parse_userbits()` fills `axprot` from `CLUSTER_NOC_AXCACHE`, and `print_errlog1_2()` printing `SeqId` from a local zero instead of `info->seqid`.
