# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw.c`
- Purpose: hardware-level orchestration above buttress/IP sublayers: platform detection, workaround and timeout setup, address-range setup, power up/down/reset, boot FW, IRQ handler dispatch, and ECC/MCA detection.
- Important symbols: `platform_init()`, `wa_init()`, `timeouts_init()`, `memory_ranges_init()`, `ivpu_hw_power_up()`, `ivpu_hw_power_down()`, `ivpu_hw_boot_fw()`, `ivpu_irq_handlers_init()`, `ivpu_hw_irq_handler()`, `ivpu_hw_uses_ecc_mca_signal()`.
- Dependencies/integration: combines `ivpu_hw_btrs*`, `ivpu_hw_ip*`, PM runtime timestamps, and test-mode/workaround knobs from `ivpu_drv.h`.
- Risks/study notes: address maps differ sharply between 37xx and later parts. Power transitions interleave D0i3, workpoint control, host SS setup, AXI/NOC enablement, and IP boot; ordering is critical.
