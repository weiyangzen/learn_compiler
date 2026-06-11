# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc.h

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc.h`
- Purpose: main internal driver header defining constants, core objects (`bnx2fc_hba`, `bnx2fc_interface`, `bnx2fc_rport`, `bnx2fc_cmd`), queue sizing, DMA/task resources, and cross-file function prototypes.
- Important symbols/configuration: queue/task geometry (`BNX2FC_*_WQES_MAX`, `BNX2FC_TASKS_PER_PAGE`, payload/MTU limits), state/flag bits for adapters, sessions, and commands, firmware stats accumulation macro `BNX2FC_STATS`, and the central resource graphs linking HBA -> interface -> lport -> rport -> command/task/DMA rings.
- Integration/risk/study notes: this header ties together libfc/libfcoe, SCSI midlayer, CNIC, PCI DMA, and firmware HSI structs. Several flags are bit numbers for `set_bit/test_bit`, not masks; that convention must be preserved. `BNX2FC_STATS` uses `0xfffffff` as wraparound compensation, which is notable because the source counters are 32-bit fields.
