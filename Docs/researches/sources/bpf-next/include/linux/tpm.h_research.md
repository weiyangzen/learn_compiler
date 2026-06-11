# Research: sources/bpf-next/include/linux/tpm.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tpm.h`
- Purpose: core internal TPM header for Linux TPM 1.2/2.0 support; defines chip state, command buffer helpers, TPM2 constants, and feature-gated APIs used by transport drivers and higher TPM services.
- Important symbols/configuration: `struct tpm_chip` is the main runtime object with device nodes, ops lock, event log state, timeout/duration caches, PCR bank metadata, command attribute table, locality, and optional HMAC session state under `CONFIG_TCG_TPM2_HMAC`. `struct tpm_class_ops` abstracts bus-specific I/O (`send`, `recv`, `cancel`, locality, clock control). `struct tpm_buf` is the command builder/parser. Many enums mirror TPM2 spec values for algorithms, handles, return codes, command codes, attributes, and timings.
- Dependencies: kernel device/core headers, ACPI, hwrng, crypto hash/AES metadata, and config flags `CONFIG_TCG_TPM`, `CONFIG_TCG_TPM2_HMAC`, `CONFIG_ACPI`.
- Integration role: this is the shared ABI between TPM core code and TPM bus drivers; inline helpers like `tpm_ret_to_err()`, `tpm2_handle_mso()`, `tpm_is_firmware_upgrade()`, and auth/session append helpers shape how command marshaling and error normalization happen across the stack.
- Risks: many structures are wire-format-sensitive (`__packed`, big-endian `tpm_header`); stale `TPM_MAX_HASHES` must track `enum tpm_algorithms`; the disabled-config stubs silently return `-ENODEV`/`NULL`; `tpm_ret_to_err()` intentionally collapses many TPM errors to `-EPERM`, so callers needing precise TPM RCs must preserve raw status.
- Study notes: follow `tpm_chip.ops` ownership rules around `ops_sem`; `tpm_buf` helpers and auth-session helpers are the most reusable surface; `groups[3 + TPM_MAX_HASHES]` shows sysfs exposure depends on active PCR banks.
