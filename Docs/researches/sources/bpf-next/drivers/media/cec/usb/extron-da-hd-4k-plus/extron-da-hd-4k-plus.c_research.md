# Research: sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.c`
- Purpose: large serio-based driver for Extron HDMI splitters, combining serial protocol handling, multiple CEC adapters, V4L2 EDID/video-node exposure, optional automatic splitter behavior, and delayed setup because the hardware may boot slowly.
- Important symbols: serial helpers `extron_send_*`, EDID parsing/updating (`extron_parse_edid`, `extron_write_edid`, `update_edid_work`), message parser `extron_interrupt`, per-port work `extron_irq_work_handler`, CEC adapter ops, V4L2 ioctl ops, async `extron_setup_thread`.
- Dependencies/integration: `serio`, `cec`, `v4l2`, workqueues, kthreads, completions, module params `debug`, `vendor_id`, `manufacturer_name`, `hpd_never_low`. The driver creates one CEC adapter and one V4L2 video device per physical input/output port.
- Risks: several code paths assume paired payload bytes; review EDID/data copy loops for odd-length handling. Setup/error recovery is complex because adapters can become visible before full device bring-up; the extra `cec_get_device()` reference is crucial. Serial parser is string/protocol-heavy and tolerant of malformed input, but behavior depends on exact Extron reply formats.
- Study notes: with `vendor_id` unset, userspace owns CEC configuration; with `vendor_id` set, the driver self-configures input as TV and outputs as Playback devices and internally processes messages using `cec-splitter.c`. EDID aggregation computes the input EDID from the intersection of output capabilities.
