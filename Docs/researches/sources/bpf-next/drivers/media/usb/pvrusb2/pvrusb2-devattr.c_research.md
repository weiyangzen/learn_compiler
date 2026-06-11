# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-devattr.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-devattr.c`
**Purpose:** Compile-time hardware database for pvrusb2 devices, including USB IDs, firmware filenames, board feature flags, chip client tables, routing schemes, and DVB frontend/tuner attach callbacks. **Key symbols/config:** many `pvr2_device_desc` instances (`29xxx`, `24xxx`, `73xxx`, `750xx`, `160000`, etc.), `pvr2_device_table[]`, `MODULE_FIRMWARE()` entries, and optional DVB attach helpers like `pvr2_tda10048_attach()` or `pvr2_si2168_attach()`. **Deps/integration:** consumed by probe/hardware-init code via `usb_device_id.driver_info`; DVB sections depend on frontend/tuner modules when enabled. **Risks:** large reverse-engineered matrix with board-specific magic, conditional compilation, and sparse tables; wrong descriptor data would misroute signals or firmware expectations. **Study notes:** this is the authoritative source for “what boards exist and how the rest of the driver should treat them”.
