# Research: sources/bpf-next/drivers/accel/habanalabs/common/decoder.c

Source group: `group-000978-7e6e0c1e1403`
Grouped report: `Docs/researches/groups/group-000978-7e6e0c1e1403_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/decoder.c`
- Purpose: minimal decoder-subsystem support for abnormal interrupt handling and per-context decoder shutdown.
- Important symbols/configuration:
  - `VCMD_CONTROL_OFFSET`, `VCMD_IRQ_STATUS_OFFSET` and bit masks define the decoder command/interrupt register interface.
  - `dec_print_abnrm_intr_source()` formats abnormal interrupt causes from status bits.
  - `dec_abnrm_intr_work()` reads/clears interrupt status, maps bits to notifier events, and escalates TIMEOUT to a device reset.
  - `hl_dec_init()` allocates one `hl_dec` per `asic_prop.max_dec`, initializes work items, and queries base addresses via `asic_funcs->get_dec_base_addr`.
  - `hl_dec_ctx_fini()` writes zero to each enabled decoder’s control register when a context is torn down.
- Dependencies:
  - Relies on MMIO helpers (`RREG32`, `WREG32`), notifier/reset helpers, and ASIC properties such as `max_dec` and `decoder_enabled_mask`.
- Integration role:
  - Hooks the decoder block into the device reset/notifier infrastructure and ensures lingering decoder execution is stopped when a context exits.
- Risks:
  - Timeout abnormal interrupts force reset; ENDCMD/BUSERR/ABORT only notify, so correct status classification matters.
  - `hl_dec_ctx_fini()` is broad: it stops all enabled decoders for the context teardown path, so callers must ensure no valid decoder work should survive that moment.
- Study notes:
  - This file is intentionally narrow. The main thing to understand is the interrupt-status-to-reset/notifier mapping.
