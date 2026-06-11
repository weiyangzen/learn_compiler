# Research: sources/bpf-next/drivers/char/tpm/tpm_i2c_nuvoton.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_i2c_nuvoton.c`
Purpose: Nuvoton WPCT301/NPCT* I2C TPM driver implementing a TPM 1.2-style FIFO/status transport with optional IRQ-assisted waits. Important symbols: SMBus block helpers, `i2c_nuvoton_wait_for_stat()`, `i2c_nuvoton_recv()` with `TPM_STS_RESPONSE_RETRY`, `i2c_nuvoton_send()`, IRQ handler `i2c_nuvoton_int_handler()`, and `get_vid()`. Dependencies/integration: uses `tpm_class_ops`, optional DT/I2C match data to mark TPM2, and interrupt capability wired through `TPM_CHIP_FLAG_IRQ`. Risks/study notes: retry logic spans transport and TPM-level retries; VID probing includes a fallback read from FIFO due to known firmware bugs; correctness depends on chip-specific burst-count and interrupt behavior.
