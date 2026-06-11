# Research: sources/bpf-next/drivers/usb/misc/chaoskey.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/chaoskey.c`
- Purpose: USB driver for Altus Metrum ChaosKey and Alea I hardware RNG devices, exposing both a character device and a `hwrng` provider.
- Important symbols/config: `struct chaoskey` holds device state, `CHAOSKEY_BUF_LEN` caps packet size, `NAK_TIMEOUT` and `ALEA_FIRST_TIMEOUT` tune blocking behavior, and `chaoskey_rng_read()` gives kernel RNG priority via `rng_lock`.
- Dependencies: USB bulk IN endpoint discovery, URBs, autosuspend (`usb_autopm_get/put_interface()`), `hwrng_register()`, wait queues, and file operations for `/dev/chaoskey*`.
- Integration role: `probe()` allocates the device, registers a USB minor via `chaoskey_class`, optionally registers the hardware RNG, and uses the same shared input buffer for both kernel entropy consumers and userspace readers.
- Risks: hardware RNG registration failure is non-fatal, so the character device may exist without kernel RNG integration; the design serializes readers heavily, and timeouts are converted from `-ETIMEDOUT` to `-EAGAIN` for userspace; disconnect/open/release correctness depends on the global `chaoskey_list_lock`.
- Study notes: the Alea-specific long first-read timeout is keyed off vendor ID and reset again on resume; successful reads consume bytes from a single shared buffer tracked by `valid` and `used`.
