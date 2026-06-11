# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-fw.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-fw.c`
- Purpose: low-level firmware downloader and boot-status manager for SAA7164 rev2/rev3 devices.
- Important symbols/configuration:
  - Firmware filenames/sizes: `v4l-saa7164-1.0.2-3.fw` and `NXP7164-2010-03-10.1.fw`.
  - `struct fw_header` describes image segments and versioning from the firmware blob.
  - Poll helpers `saa7164_dl_wait_ack()` / `saa7164_dl_wait_clr()` synchronize with bootloader handshake registers.
  - `saa7164_downloadimage()` copies image chunks into MMIO download windows and drives the ready/ack protocol.
  - `saa7164_downloadfirmware()` handles three cases: already booted, ROM bootloaders still booting, or full disk upload including optional second-stage bootloader.
- Dependencies:
  - Linux firmware loader, MMIO access macros from `saa7164.h`, register constants from `saa7164-reg.h`.
- Integration role:
  - Required early in probe before descriptor parsing, bus setup, I2C registration, or media-node registration can succeed.
- Risks:
  - `srcbuf` always allocates 4 MiB regardless of actual image size.
  - Timeouts are open-coded with mixed units (`timeout -= 10` while sleeping 100 ms or 10 ms), so names are more symbolic than exact.
  - Heavy use of raw header arithmetic and mixed bootloader/firmware offsets is easy to misread; comments even note a possible bounds issue for older firmware.
  - Logging uses `KERN_ERR` for normal progress in some paths (`starting firmware download(...)`), which can pollute error logs.
- Study notes:
  - Read this alongside `saa7164-reg.h` to understand the download mailbox protocol and boot-status bits.
  - The device apparently supports ROM + staged firmware boot; the code preserves that model instead of assuming a single monolithic image.
