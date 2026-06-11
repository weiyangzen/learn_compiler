# Research: sources/bpf-next/drivers/char/tpm/tpm_atmel.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_atmel.c`
- Legacy Atmel TPM 1.1 platform driver using SuperIO probing plus platform-device registration rather than modern bus enumeration.
- Key symbols: `atmel_verify_tpm11()`, `atmel_get_base_addr()`, `tpm_atml_send()/recv()/status()/cancel()`, `tpm_atmel` ops, and module init/exit glue.
- Dependencies: direct port I/O (`inb/outb`), I/O region reservation, platform driver/device core, and generic TPM lifecycle helpers.
- Integration role: vendor-specific hardware frontend exposing an old Atmel register interface through the common TPM stack.
- Risks/study notes: this is highly hardware-specific and uses global `pdev`; cleanup ordering and manual region ownership are more brittle than bus-managed drivers.
