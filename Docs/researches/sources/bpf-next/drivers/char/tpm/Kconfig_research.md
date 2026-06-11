# Research: sources/bpf-next/drivers/char/tpm/Kconfig

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/Kconfig`
- Top-level menu `TCG_TPM` gates the TPM subsystem, requires `HAS_IOMEM`, implies `SECURITYFS`, and selects core crypto/hash metadata support; this is the configuration root for all TPM char drivers in this subset.
- `TCG_TPM2_HMAC` enables TPM2 request/response integrity and bus encryption, pulling in ECDH, AES-CFB, SHA-256, and crypto utility libraries; it materially changes the security model and runtime overhead of TPM2 traffic.
- `HW_RANDOM_TPM` exposes TPM RNG via `hwrng`, with a careful `depends on` expression preventing illegal built-in/module combinations.
- Transport and vendor options split into reusable cores (`TCG_TIS_CORE`, `TCG_TIS`, `TCG_CRB`) and bus/vendor frontends (`SPI`, `I2C`, `CR50`, `ATMEL`, `INFINEON`, `XEN`, `SVSM`, `FTP M TEE`, `LOONGSON`, etc.); `source "drivers/char/tpm/st33zp24/Kconfig"` pulls in ST33-specific transport configs.
- Risk/study note: feature coverage and binary composition are heavily Kconfig-driven; event log access depends on platform firmware support (`ACPI`, `EFI`, `OF`), and disabling ACPI removes BIOS event log availability per the help text.
