# Research: sources/bpf-next/drivers/misc/mei/mei_dev.h

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/mei_dev.h`
- Purpose: central internal header for the Intel MEI core; defines device/client state machines, core structs, hardware ops ABI, queue limits, timeout storage, and helper inlines used by multiple transport backends.
- Important symbols: `enum file_state`, `enum mei_dev_state`, `enum mei_dev_pxp_mode`, `enum mei_cb_file_ops`, `enum mei_pg_event`, `enum mei_pg_state`; core objects `struct mei_cl`, `struct mei_me_client`, `struct mei_cl_cb`, `struct mei_hw_ops`, `struct mei_device`.
- Important configuration/state: `MEI_CLIENTS_MAX`, `MEI_MAX_OPEN_HANDLE_COUNT`, TX queue limits, `MEI_FW_STATUS_MAX`, `MEI_MAX_FW_VER_BLOCKS`; `struct mei_device` carries protocol feature bits (`hbm_f_*`), runtime PM / PG state, work items, client maps, DMA ring descriptors, timeouts, and flexible hardware-private tail `hw[]`.
- Dependencies: Linux char-dev/poll/file infrastructure, MEI UAPI and bus headers, plus local `hw.h` and `hbm.h`; hardware-specific drivers fill `struct mei_hw_ops`.
- Integration role: this is the contract between MEI core logic and transport-specific implementations such as PCI ME/TXE/CSC and VSC; the inline wrappers (`mei_hw_reset()`, `mei_write_message()`, `mei_read_hdr()`, etc.) are the narrow call surface used by core code.
- Risks: many state fields are lock-sensitive (`device_lock`, `rd_completed_lock`, wait queues, bitmaps); inconsistent use of `dev->ops` or mis-sized buffers around slot conversion helpers can corrupt protocol framing; `kind` string comparisons gate behavior for GSC/GSCFI; `hw[]` means allocation size must match backend private struct size.
- Study notes: trace `mei_device_init()`, `mei_register()`, `mei_start()/restart()/stop()`, interrupt handlers, and `mei_cl_*` send/receive paths to understand how this state is exercised.
