# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_debugfs.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_debugfs.c`
- Purpose: debugfs support for dumping Tx/Rx descriptor rings per q_vector.
- Important symbols: seqfile callbacks for descriptor iteration, `fm10k_dbg_q_vector_init`/`exit`, `fm10k_dbg_intfc_init`/`exit`, `fm10k_dbg_init`/`exit`.
- Dependencies: `debugfs`, `seq_file`, ring descriptor layout macros `FM10K_TX_DESC`/`FM10K_RX_DESC`, and q_vector/ring ownership fields from `fm10k.h`.
- Integration role: creates a driver root directory, per-interface subdirectories named by PCI device, then per-q_vector directories containing one file per Tx/Rx ring that prints raw descriptor contents.
- Risks: purely diagnostic, but it exposes low-level live ring state; output correctness assumes descriptor memory is valid and not concurrently freed. The code handles unallocated rings by printing a message instead of dereferencing `NULL`.
- Study notes: useful for understanding on-wire descriptor formats and queue ownership; the show functions reveal which fields the driver considers most important for manual inspection.
