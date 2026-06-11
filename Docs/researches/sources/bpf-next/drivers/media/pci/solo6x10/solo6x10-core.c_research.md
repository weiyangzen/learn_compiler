# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-core.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-core.c`
- Purpose: central PCI probe/remove, interrupt handling, time synchronization, sysfs exposure, and subsystem lifetime management for SOLO6010/6110 devices.
- Important symbols/configuration:
  - Module params: `video_nr` for `/dev/video*` numbering and `full_eeprom` to allow dangerous full-EEPROM access.
  - `solo_set_time()` and `solo_timer_sync()` keep SOLO6110 device timers aligned to monotonic host time.
  - `solo_isr()` acknowledges all interrupt bits early, then fans out to P2M, I2C, video-in, encoder, and G.723 handlers.
  - `free_solo_dev()` tears down subdevices in reverse order before disabling interrupts and PCI state.
  - Sysfs attributes expose EEPROM, P2M timeouts, SDRAM size/layout, TW28xx presence, input map, and capture intervals; `sdram` is a binary sysfs file backed by P2M DMA reads.
  - `solo_pci_probe()` performs MMIO setup, chip variant detection, PLL/timer init, IRQ registration, I2C init, DMA engine setup, then initializes all subcomponents.
- Dependencies:
  - V4L2 device core, PCI, sysfs, ktime, and numerous local subsystems (`solo_p2m_*`, `solo_i2c_*`, `solo_v4l2_*`, `solo_enc_*`, `solo_g723_*`, etc.).
- Integration role:
  - This is the top-level lifecycle owner for the multi-function capture device.
- Risks:
  - `eeprom_store()` casts arbitrary sysfs input bytes to `u16 *`; alignment and endianness assumptions are explicit but blunt.
  - Sysfs EEPROM write access is powerful; `full_eeprom` is guarded only by a module param and warning text.
  - `solo_pci_remove()` retrieves `pci_get_drvdata(pdev)` as `struct v4l2_device *` and then `container_of` to `solo_dev`; that matches `v4l2_device_register()` usage only if PCI drvdata is set accordingly elsewhere.
- Study notes:
  - Follow the init order in `solo_pci_probe()` to understand dependencies among display, GPIO, TW28, V4L2, encoder, and audio blocks.
