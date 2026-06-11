# Research: sources/bpf-next/include/linux/dlm_plock.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dlm_plock.h`
Purpose: POSIX lock shim API layered on top of DLM lockspaces.

Important symbols: `dlm_posix_lock()`, `dlm_posix_unlock()`, `dlm_posix_cancel()`, and `dlm_posix_get()`. Dependencies are the DLM lockspace type from `<uapi/linux/dlm_plock.h>`, plus `struct file` and `struct file_lock`.

Integration role: clustered filesystems can route POSIX byte-range locking through DLM using a numeric object identifier (`u64 number`) plus normal VFS file-lock structures. Risk is that this header provides no fallback or extra contract text; behavior details are implementation-defined elsewhere.

Study notes: this is a narrow bridge interface, not a full locking model description.
