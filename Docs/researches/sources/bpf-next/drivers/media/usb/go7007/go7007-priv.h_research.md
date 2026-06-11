# Research: sources/bpf-next/drivers/media/usb/go7007/go7007-priv.h

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/go7007-priv.h`
- Purpose: private internal contract for the GO7007 driver family, defining board IDs, sensor/audio capability flags, the central `struct go7007`, and cross-file function prototypes/macros.
- Important symbols: `GO7007_BOARDID_*` identifies supported boards; `GO7007_SENSOR_*` and `GO7007_AUDIO_*` flags describe capture ASIC wiring; custom V4L2 motion-detection control IDs are defined on top of `V4L2_CID_DETECT_CLASS_BASE`.
- `struct go7007_board_info` is the board-description ABI: sensor geometry/rate, audio clocking, declared I2C peripherals, input routing tables, and buffer capability.
- `struct go7007_hpi_ops` abstracts the host interface transport with hooks for reset, interrupt I/O, streaming control, firmware upload, and command sending. Macros like `go7007_write_addr()` wrap these ops.
- `struct go7007` is the shared runtime state: V4L2 device/control state, streaming queues, parser state, motion-detection config/maps, audio callback plumbing, I2C adapter, and HPI transport context.
- Risks/study notes: comments mention an `hpi_lock` mutex, but only `hw_lock`/`serialize_lock` exist in the visible struct, so the comment is stale. Prototypes include functions not shown here (`go7007_i2c_remove`, driver core routines), making this header the main dependency spine for the rest of the subset.
