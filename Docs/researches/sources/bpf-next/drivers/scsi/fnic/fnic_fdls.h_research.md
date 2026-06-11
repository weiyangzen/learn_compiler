# Research: sources/bpf-next/drivers/scsi/fnic/fnic_fdls.h

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_fdls.h`
Purpose: shared FDLS/FIP/FCoE control-plane definitions: state enums, flags, target/iport/fabric structures, oxid encoding, and cross-file function declarations.

- Important symbols: OXID helpers (`FNIC_OXID_ENCODE`, `FNIC_FRAME_TYPE`, `FNIC_OXID_IDX`), fabric/target state enums (`fnic_fdls_state_e`, `fdls_tgt_state_e`, `fnic_iport_state_e`), main runtime structs (`fnic_fdls_fabric_s`, `fnic_tport_s`, `fnic_oxid_pool_s`, `fnic_iport_s`, `rport_dd_data_s`).
- Configuration/constants: frame type namespaces (`FNIC_FRAME_TYPE_*`) encode fabric/FDMI/target exchange classes into OXID high bits; `FNIC_FRAME_HT_ROOM` and `FNIC_FCOE_FRAME_MAXSZ` size raw frame buffers; feature flags mark FPMA learned, target busy/deleted, FDMI active, first link up.
- Dependencies: includes `fnic_stats.h` and `fdls_fc.h`, and exposes contracts consumed by `fnic_fcs.c`, `fnic_scsi.c`, `fip.c`, and FDLS discovery code.
- Integration role: central ABI between source files in this driver subset; `rport_dd_data_s` is especially important because `fnic_main.c` sizes FC transport private data from it and `fnic_scsi.c`/`fnic_fcs.c` depend on it.
- Risks: many state/flag transitions are macro writes with no barriers or validation; several fields are `void *` (`iport` in `fnic_tport_s`, `arg1` in events), so type safety is manual.
- Study notes: use this header as the map for understanding lifetimes and ownership: `fnic` owns `iport`, `iport` owns discovered `tport`s and the oxid pool, and FC transport `rport->dd_data` points back into that graph.
