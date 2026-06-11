# Research: sources/bpf-next/drivers/char/tpm/tpm_crb.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_crb.c`
- TPM2 CRB transport driver for ACPI-described devices, handling multiple start methods including plain CRB, ACPI-start, ARM SMC, Arm FF-A, and Microsoft Pluton doorbells.
- Key symbols: `struct crb_priv`, locality/control helpers (`__crb_request_locality`, `__crb_cmd_ready`, `__crb_go_idle`), `crb_send()/recv()/cancel()`, `crb_map_io()`, `crb_acpi_probe()`, and `tpm_crb` ops.
- Dependencies: ACPI TPM2 table parsing, memory-resource mapping, optional ARM SMCCC and FF-A hooks, generic TPM lifecycle, and PM via `tpm_pm_suspend()/resume()`.
- Integration role: primary TPM2 firmware/hardware transport on modern ACPI systems; it sets `TPM_CHIP_FLAG_TPM2`, bootstraps the chip, optionally disables hwrng on AMD x86, then registers with the common core.
- Risks/study notes: this file is quirk-heavy because firmware tables are often inconsistent; start-method-specific behavior, resource fixups, and locality/control register sequencing are the critical study areas.
