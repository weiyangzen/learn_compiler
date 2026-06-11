# Research: sources/bpf-next/drivers/scsi/aacraid/commctrl.c

Source group: `group-003170-9b1cfc5cfb95`
Grouped report: `Docs/researches/groups/group-003170-9b1cfc5cfb95_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/commctrl.c`

- Purpose: userspace control/management entry points; implements ioctl handling for raw FIB submission, adapter-event FIB contexts, raw SRB passthrough, PCI/HBA info queries, and reset requests.
- Important symbols/config:
  - `aac_do_ioctl()` is the top-level dispatcher; it serializes calls with `dev->ioctl_mutex` and lets `aac_dev_ioctl()` handle disk/container-specific ioctls first.
  - FIB user path: `ioctl_send_fib()` copies a user-supplied `hw_fib`, optionally reallocates a larger coherent buffer when user size exceeds negotiated `max_fib_size`, sends it, and copies the reply back.
  - Adapter event context lifecycle: `open_getadapter_fib()`, `next_getadapter_fib()`, `close_getadapter_fib()`, `aac_close_fib_context()`.
  - Raw passthrough: `aac_send_raw_srb()` accepts `user_aac_srb`, maps user SG buffers into DMA, chooses native HBA or legacy SRB submission, and returns an `aac_srb_reply`.
- Dependencies visible here: `aac_fib_alloc/free/init/send/complete`, `aac_hba_send`, `aac_reset_adapter`, kernel compat syscall handling, DMA mapping, user-copy helpers, and `dev->hba_map` device typing.
- Integration role:
  - Bridges management tools/userspace utilities to the same firmware transport used by kernel I/O paths.
  - Reuses native-HBA request format for raw passthrough when the target is `AAC_DEVTYPE_NATIVE_RAW`; otherwise falls back to `ScsiPortCommand{,64}`.
  - Maintains asynchronous adapter-initiated FIB delivery through per-user `aac_fib_context` queues.
- Risks:
  - This is a privileged attack surface; only some commands are capability-gated (`CAP_SYS_ADMIN` in raw SRB path), and malformed sizes/SG layouts are explicitly handled but remain high-risk.
  - `close_getadapter_fib()` walks `dev->fib_list` before taking `fib_lock`, so list traversal concurrency is a point to inspect.
  - Dynamic replacement of `fibptr->hw_fib_va` in `ioctl_send_fib()` depends on careful cleanup ordering.
  - Raw SRB path allocates and DMA-maps per-SG kernel buffers copied from userspace; mistakes here can leak, overrun, or misreport transfer lengths.
- Study notes:
  - Follow `aac_do_ioctl()` first, then the two main branches: FIB submission and raw SRB submission.
  - Compare native-HBA reply synthesis in `aac_send_raw_srb()` with kernel completion handling in `aachba.c`; they are intentionally parallel but not identical.
  - The event-context path explains how adapter-initiated FIBs reach userspace consumers.
