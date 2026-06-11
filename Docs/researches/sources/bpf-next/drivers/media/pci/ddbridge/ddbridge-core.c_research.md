# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-core.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-core.c`
- Purpose: main `ddbridge` core for Digital Devices PCIe DVB bridges. It owns port discovery, DMA buffer setup, TS input/output streaming, frontend attach/detach, redirect chains between inputs and outputs, interrupt work handling, flash reads, sysfs attributes, temp/fan control, and character-device lifecycle.
- Important symbols/configuration: module params such as `adapter_alloc`, `ci_bitrate`, `ts_loop`, `xo2_speed`, `alt_dma`, `no_init`, `stv0910_single`, `dma_buf_num`, `dma_buf_size`, `dummy_tuner`; global `ddbs[]` registry; `redirect_lock`; workqueue `ddb_wq`. Central flows include `ddb_ports_init()`, `ddb_buffers_alloc()`, `ddb_ports_attach()`, `ddb_init()`, and `ddb_init_ddbridge()`.
- DMA/TS path: `ddb_set_dma_table*()` programs hardware DMA descriptor tables; `ddb_input_start/stop*()` and `ddb_output_start/stop()` arm TS and DMA registers; `input_work()` and `output_work()` are IRQ-deferred workers that update DMA state, push packets into DVB demux via `dvb_dmx_swfilter_packets()`, and wake blocking readers/writers. CI/loop userspace access is exposed through `ts_read`, `ts_write`, `ts_poll`, `ts_open`, `ts_release`.
- Frontend/board integration: many demod/tuner attach helpers select hardware based on `port->type` and I2C probing. `ddb_port_probe()` classifies ports by probing CXD/XO2/STV/DRXK/etc. devices, and `dvb_input_attach()` wires demux/net/frontend objects plus special cases for MAX/MCI/XO2/CI hardware.
- Control/config surface: sysfs attributes expose versioning, IRQ counters, gap/fmode tuning, serial numbers, LED/fan/temp state, redirect control, and device IDs. There is also a simple char device with unsupported ioctl path (`ddb_ioctl()` always `-ENOTTY`).
- Dependencies: Linux DVB core, PCI/DMA/I2C/workqueue APIs, many frontend/tuner drivers (`stv090x`, `stv0910`, `cxd2841er`, `tda18212`, `mxl5xx`, MCI/SX8, CI support), plus local register/I/O helpers.
- Risks/study notes: many paths assume partially populated `port->input[]` / `port->output`; teardown relies on `attached` stage machine and careful ordering. Redirect logic mixes mutexes with DMA running checks and is easy to misread. `flashio()` has an explicit big-endian FIXME. Buffer sizing is constrained in init, but alloc failure returns generic `-1` in several places, reducing diagnosability.
