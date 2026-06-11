# Research: sources/bpf-next/drivers/hid/hid-u2fzero.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-u2fzero.c`
Purpose: exposes U2F Zero / NitroKey U2F vendor HID functions as a pluggable LED blink interface and a hardware RNG source.

Important symbols/configuration: `hw_configs[]` abstracts per-revision command bytes; `u2f_hid_msg`/`u2f_hid_report` model the 64-byte U2F HID framing; `u2fzero_send()` sends wink commands; `u2fzero_recv()` submits an interrupt URB, issues an output report, and waits for completion; `u2fzero_brightness_set()` maps any nonzero brightness to wink; `u2fzero_rng_read()` issues an RNG command and copies safe payload length.

Dependencies/integration: mixes HID, `hidraw`, LEDs, `hwrng`, and raw USB URB plumbing. Probe starts with `HID_CONNECT_HIDRAW`, derives the hidraw minor for user-visible LED/RNG names, and reuses usbhid URB metadata to construct its own interrupt URB.

Risks: `u2fzero_fill_in_urb()` return value is ignored in probe, so LED/RNG setup can proceed even if URB allocation/fill failed; buffer sizing/report-size interaction is subtle (`hid_hw_output_report` uses `sizeof(struct u2f_hid_msg)` while the outbound buffer stores `struct u2f_hid_report`); transport is serialized by a mutex but read timeout/error paths only return zero bytes to hwrng callers. Study notes: strong example of a HID driver exporting non-input kernel subsystems.
