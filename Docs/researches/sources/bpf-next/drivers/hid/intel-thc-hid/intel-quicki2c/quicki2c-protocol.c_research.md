# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.c`
Purpose: implements HIDI2C command encoding and transfer flows over THC DMA/PIO: power, device descriptor, report descriptor, get/set report, output report, and reset handling. Important symbols: `quicki2c_init_write_buf()`, `quicki2c_encode_cmd()`, `write_cmd_to_txdma()`, `quicki2c_get_device_descriptor()`, `quicki2c_get_report()`, `quicki2c_set_report()`, and `quicki2c_reset()`.

Dependencies/integration: sits under the HID ll-driver and over THC DMA helpers, using `struct hidi2c_*` layouts from the kernel HID-over-I2C headers. Risks/study notes: buffer length construction and packet validation are central; there are explicit fallbacks for devices with bad max input/output declarations, and reset recovery includes a manual read path if interrupt-based reset acknowledgment is missed.
