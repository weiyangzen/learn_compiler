# Research: sources/bpf-next/drivers/usb/c67x00/c67x00-sched.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/c67x00/c67x00-sched.c`
- Purpose: host-side transfer scheduler for Cypress C67X00. It owns URB enqueue/dequeue, per-endpoint queues, TD construction, frame budgeting, hardware submission, and completion/giveback.
- Important symbols:
  - `struct c67x00_ep_data`: per-endpoint queue state plus `next_frame` for INT/ISOC pacing.
  - `struct c67x00_td`: mixed HW/SW TD object; HW fields are little-endian and mirror device memory layout.
  - `struct c67x00_urb_priv`: per-URB scheduler metadata, including port, ISOC packet index, endpoint binding.
  - Control stages are encoded in `urb->interval` and `td->privdata` via `SETUP_STAGE/DATA_STAGE/STATUS_STAGE`.
  - Frame helpers `frame_add`, `frame_after`, `frame_after_eq` implement 11-bit frame wraparound using `HOST_FRAME_MASK`.
- Dependencies/configuration:
  - Uses low-level HPI/host helpers from `c67x00.h` / `c67x00-hcd.h`: frame read, TD pointer management, device memory read/write, SOF/EOP enable/disable.
  - Uses Linux USB HCD APIs (`usb_hcd_link_urb_to_ep`, `usb_hcd_giveback_urb`, toggle helpers, pipe decoding).
  - Scheduler work runs on `system_highpri_wq`.
- Integration role:
  - `c67x00_urb_enqueue()` allocates `urb->hcpriv`, attaches to endpoint queue, initializes control/ISOC state, and kicks scheduling.
  - `c67x00_fill_frame()` rebuilds the device TD list each frame in priority order: ISOC, INT, CONTROL, BULK.
  - `c67x00_send_frame()` DMA-writes TDs and buffers into controller memory and arms `current_td`.
  - `c67x00_check_td_list()` parses finished TDs back from device memory, updates toggles, completes URBs, and handles short packets/errors.
  - `c67x00_do_work()` is the scheduler state machine: wait for current frame done, reap TDs, optionally build/send next frame, disable SOF/EOP when idle.
- Risks:
  - Control-stage state piggybacks on `urb->interval`, which is non-obvious and easy to misuse.
  - `c67x00_release_urb()` linearly scans all TDs to detach an URB; comment already notes scaling concerns.
  - `c67x00_ep_data_alloc()` list insertion looks suspicious: new endpoint is `list_add()`ed before an ordered insert path that checks `list_empty(&ep_data->node)`, which will then be false.
  - `c67x00_clear_pipe()` mutates the TD list while callers also iterate it; code compensates manually, so list integrity is a sensitive area.
  - Several `-EMSGSIZE` returns mean “frame/buffer budget exhausted”, not a protocol error.
- Study notes:
  - Trace the lifecycle `urb_enqueue` -> `*_add_*_urb` -> `create_td` -> `send_frame` -> `parse_td` -> `handle_*` -> `giveback`.
  - Toggle handling is central: `SEQ_SEL`, `td_sequence_ok()`, and post-completion `usb_settoggle()` are there to recover from in-flight dequeues and short packets.
  - ISOC differs materially: one TD per packet/frame slot, per-packet status in `iso_frame_desc[]`, completion only after the last packet.
