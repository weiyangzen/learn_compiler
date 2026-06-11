# Research: sources/bpf-next/drivers/media/pci/smipcie/smipcie-main.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie-main.c`
- Purpose: main SMI PCIe DVB driver for DVBSky/TechnoTrend boards, covering hardware init, software I2C, DMA setup, DVB demux/frontend hookup, IRQ dispatch, and PCI probe/remove.
- Important symbols/configuration:
  - `smi_hw_init()` programs muxing, DTV registers, clears interrupts, resets demods.
  - Software I2C is implemented with per-line GPIO-style control over `I2C_A_SW_CTL` and `I2C_B_SW_CTL`, registered via `i2c_bit_add_bus()`.
  - Transport DMA path:
    - `smi_port_init()` allocates up to two coherent DMA buffers per TS port and sets register offsets per port.
    - `smi_dma_xfer()` runs in `system_bh_wq`, inspects completion state, feeds TS packets to `dvb_dmx_swfilter_packets()`, and restarts DMA.
    - `smi_start_feed()` / `smi_stop_feed()` reference-count demux users and control DMA/interrupt enablement.
  - Frontend attach logic supports `m88ds3103+ts2020`, `m88ds3103+m88rs6000t`, and `si2168+si2157`.
  - Probe sequence: PCI enable -> MMIO map -> DMA mask -> hardware init -> I2C init -> TS ports -> IR -> optional MSI -> shared IRQ request.
- Dependencies:
  - DVB core/demux/dmxdev/net, rc-core, i2c-algo-bit, frontend/tuner modules, Linux workqueues and DMA APIs.
- Integration role:
  - Full-stack PCI media driver for SMI bridge cards; unlike SAA7164 it does direct register programming and bit-banged I2C rather than firmware RPC.
- Risks:
  - `disable_work_sync(&port->bh_work)` and `enable_and_queue_work(system_bh_wq, &port->bh_work)` are unusual helpers; correctness depends on newer kernel workqueue semantics.
  - `smi_add_i2c_client()` does not check for `ERR_PTR` from `i2c_new_client_device()`, only driver binding.
  - `smi_remove()` always calls `smi_ir_exit(dev)` even if `smi_ir_init()` failed in probe unwinding paths; probe does guard those paths, but lifecycle remains worth tracing.
  - EEPROM MAC reads always use `dev->i2c_bus[0]`; if board routing differs, MAC sourcing would be rigid.
- Study notes:
  - This file is the center of the smipcie driver; pair it with `smipcie.h` for register meanings and `smipcie-ir.c` for the IR side path.
