# Research: sources/bcc/tools/ttysnoop.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/ttysnoop.py`
Purpose: snoop live writes to a specific tty/pts device by tracing `tty_write` and copying user buffers into BPF-managed output records. Important symbols/configuration: `data_t`, `data_map`, `do_tty_write`, device inode substitution via `PTS`, runtime text substitution for `USER_DATASIZE`/`USER_DATACOUNT`, and feature-detection replacements for `PROBE_TTY_WRITE`, `IOV_ITER_TYPE_NAME`, `CASE_ITER_UBUF_TEXT`, and perf-vs-ring-buffer output. Dependencies/integration: BCC feature probes (`support_kfunc`, `kernel_struct_has_field`), kernel `iov_iter`/`kvec` layout, tty inode filtering via `stat(path).st_ino`, and terminal clearing via `subprocess.call("clear")`. Risks/study notes: the script is intentionally version-adaptive but therefore packed with kernel-version/layout branches; truncation is expected for long writes, verifier workarounds are encoded as text substitutions, and correctness depends on matching evolving `tty_write` and `iov_iter` ABIs.
