# Research: sources/bpf-next/fs/dlm/lowcomms.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/lowcomms.h`
- Purpose: public interface for low-level DLM communications plus size/hash helpers.
- Important symbols: `DLM_MIDCOMMS_OPT_LEN`, `DLM_MAX_APP_BUFSIZE`, `CONN_HASH_SIZE`, inline `nodeid_hash()`.
- Dependencies: includes `dlm_internal.h` for wire struct sizes like `struct dlm_opts`.
- Integration role: consumed by `midcomms`, `memory`, `member`, `rcom`, and recovery paths for connection management and raw message allocation.
- Risks: declares `dlm_lowcomms_shutdown_node()` and `dlm_midcomms_receive_done()` but no implementation is visible in this subset; worth checking cross-file consistency in the full tree.
- Study notes: `DLM_MAX_APP_BUFSIZE` is the application payload budget after midcomms option headers.
