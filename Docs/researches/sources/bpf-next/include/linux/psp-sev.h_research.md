# Research: sources/bpf-next/include/linux/psp-sev.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psp-sev.h`
Purpose: very large AMD SEV/SEV-SNP public ABI and kernel helper surface. Important content includes policy bitmasks, firmware command enums, many packed command payload structs (`sev_data_*`, `sev_data_snp_*`), feature bits, and `CONFIG_CRYPTO_DEV_SP_PSP`-gated helpers such as `sev_do_cmd()`, guest lifecycle calls, firmware-page helpers, and platform init/status APIs. Integration role is binary/firmware ABI definition for virtualization and security flows; key risks are packed layout correctness, bitfield ABI sensitivity, platform-config stubs returning `-ENODEV`, and the sheer breadth of command-specific structures that must match firmware exactly.
