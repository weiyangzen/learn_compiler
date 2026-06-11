# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32.c`
- Main STM32 pinctrl/GPIO/IRQ core for classic GPIO-bank-based STM32 SoCs. It owns DT parsing, mux selection, pinconf, gpiolib bank registration, hierarchical IRQ domains, optional secure/RIF handling, and suspend/resume restoration.
- Major runtime structures:
  - `struct stm32_pinctrl` for global state, group tables, banks, clocks, pin database, IRQ mux regfields, and optional hwspinlock.
  - `struct stm32_gpio_bank` for one 16-pin bank plus backup state, IRQ types, and access-control capability flags.
  - `struct stm32_pin_backup` stores per-pin mode/bias/speed/drive/value/advcfg/skew for resume.
- Pinmux model:
  - Function numbers map to `"gpio"`, `"af0"`..`"af15"`, `"analog"`, `"reserved"`.
  - Each pin is treated as its own group.
  - DT `pinmux` cells encode pin number in bits 15:8 and function in bits 7:0 via helpers/macros from `pinctrl-stm32.h`.
  - `stm32_pmx_set_mode()` writes AFRx and MODER under spinlock and optional hwspinlock.
- Pinconf model:
  - Supports drive type, speed, bias, output level, skew delay, and STM32-specific `st,io-sync`.
  - Advanced config (`ADVCFGR`, `DELAYRL`) is only available when `match_data->io_sync_control` says so.
  - Group config storage keeps only one `unsigned long config` per group, so debug/readback of multiple applied configs is not preserved there.
- GPIO/IRQ model:
  - One gpiochip per child bank node, registered via `stm32_gpiolib_register_bank()`.
  - Hierarchical IRQ domain maps one EXTI line per bank pin and programs the shared IRQ mux through syscon `regmap_field`s.
  - Level IRQs are emulated by retriggering on EOI based on sampled GPIO level.
- Access-control features:
  - `secure_control` masks secure-only pins out of the valid mask using `SECCFGR`.
  - `rif_control` uses `CIDCFGR/SEMCR` checks and semaphore acquisition/release for ownership enforcement.
  - Optional hwspinlock serializes shared register updates across processors/contexts.
- Probe flow:
  - Gets match data, optional package filter (`st,package`), optional parent IRQ domain, optional hwspinlock, builds pin/group tables, sets up IRQ mux regfields, registers pinctrl, gathers bank child nodes/clocks/resets, enables clocks, then registers each GPIO bank.
- Resume flow restores backed-up pin state for owned GPIOs/IRQs after clocks are re-enabled.
- Risks:
  - Many state-changing paths acquire RIF semaphores, but some getters/debug paths only check validity, so access semantics are uneven.
  - `stm32_pconf_group_set()` stores only the last config value in `group->config`, which is lossy for multiple settings.
  - IRQ mux is globally shared across banks; allocation conflicts are handled with a bitmap, so misconfigured consumers can block lines across the controller.
  - Restore logic depends on backup fields being kept current by every mutating path.
- Study notes: this file is dense because it combines pinctrl, gpiochip, irqdomain, security, and PM. For architecture study, focus first on `stm32_pctl_probe()`, `stm32_pmx_set_mode()`, `stm32_pconf_parse_conf()`, and the IRQ domain callbacks.
