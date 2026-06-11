# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.h

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.h`
- Small public header for the PMC subsystem.
- Declares the invalid dword marker `PCM_DATA_INVALID_DW_VAL` and prototypes for init/alloc/free/status/read/seek/ring-dump helpers.
- Depends on kernel `struct file`, `struct seq_file`, and `struct wil6210_priv` definitions from other headers.
- Integration role is to let `debugfs.c` call into `pmc.c` without exposing internal PMC structures here.
- Study note: policy and state are intentionally hidden in `struct pmc_ctx`; this header is just the callable surface.
