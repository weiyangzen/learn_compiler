# Research: sources/bpf-next/include/linux/mmc/host.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/host.h`
- Purpose: host-controller side interface and state for the MMC subsystem, including capabilities, callbacks, power, retuning, CQE, UHS-II, and runtime state.
- Important symbols/config:
  - `struct mmc_ios` is the active electrical/protocol bus configuration: clock, vdd, bus mode, chip select, power mode, bus width, timing, signal voltage, driver type, enhanced strobe.
  - `struct mmc_host_ops` defines the host-driver contract for request submission, card detect, IRQs, tuning, voltage switch, HS400 transitions, SD Express, and UHS-II control.
  - `struct mmc_cqe_ops` defines command queue engine integration.
  - `struct mmc_host` is the central host object: caps/caps2, OCR/current, tuning state, claim/detect/IRQ state, regulators, card pointer, CQE, crypto profile, error counters, and host-private tail storage.
  - Capability bitfields are extensive: bus widths, speed modes, power behavior, UHS/HS200/HS400, SDIO IRQ behavior, CQE, crypto, SD Express/UHS-II, etc.
  - Numerous inline helpers expose host/card state (`mmc_priv`, `mmc_host_is_spi`, `sdio_irq_claimed`, `mmc_card_hs`, `mmc_card_uhs`, `mmc_card_uhs2`, `mmc_get_dma_dir`, retune helpers).
- Dependencies/integration:
  - Includes core/card/pm/UHS-II headers and the device model.
  - Used by every host controller driver and by MMC core orchestration, suspend/resume, detection, retuning, CQE, and inline crypto.
- Risks:
  - `caps`/`caps2` combinations are behavioral contracts; incorrect declaration changes probe/training/protocol paths.
  - `struct mmc_host` is large and mutable from many contexts; locking around claim, detect, IRQ, retune, and CQE state is critical.
  - `private[]` tail storage means allocation size must match driver expectations exactly.
- Study notes:
  - Read `mmc_host_ops` and `mmc_host` together; one defines what a driver must implement, the other what the core tracks around it.
