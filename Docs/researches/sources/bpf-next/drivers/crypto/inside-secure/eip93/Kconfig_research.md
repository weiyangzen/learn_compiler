# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/Kconfig

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/Kconfig`
Purpose: Kconfig entry for enabling the EIP93 hardware crypto accelerator driver.

Important symbols/configuration: `config CRYPTO_DEV_EIP93` is a tristate gated by `SOC_MT7621 || ARCH_AIROHA || ECONET || COMPILE_TEST`. It selects core crypto library/config symbols for AES, DES, skcipher, AEAD, authenc, MD5, SHA1, and SHA256.

Dependencies: architecture/platform config plus the selected crypto framework pieces. No source-level runtime dependency details are present here.

Integration role: this is the configuration contract for the EIP93 driver set built by the local `Makefile`. The help text documents the supported algorithm families and modes exposed when the IP supports them.

Risks: support is conditional not just on config but on actual IP capabilities, so the help text is broader than any single SoC instance. The selects ensure software infrastructure is present, but not necessarily that every advertised offload mode exists in hardware.

Study notes: the help text is the only visible high-level behavior summary for EIP93 in this subset. It frames the likely scope of `eip93-cipher`, `eip93-aead`, and `eip93-hash` without exposing their code here.
