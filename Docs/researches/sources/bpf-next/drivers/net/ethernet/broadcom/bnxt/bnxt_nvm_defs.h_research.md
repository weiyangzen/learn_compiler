# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_nvm_defs.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_nvm_defs.h`
- Purpose: enumerates NVRAM directory item types, extension/attribute bits, and package-log field positions.
- Important symbols/config: `enum bnxt_nvm_directory_type`, `BNX_DIR_ORDINAL_FIRST`, `BNX_DIR_EXT_*`, `BNX_DIR_ATTR_*`, and `enum bnxnvm_pkglog_field_index`.
- Dependencies: consumed mainly by ethtool/NVM flashing and package-version parsing.
- Integration role: gives symbolic names to firmware directory entries used for reads, writes, package install, and executable image classification.
- Risks: these numeric values are firmware ABI; mistakes here would target the wrong NVRAM entry or misparse package logs.
- Study notes: use together with the flashing helpers to map which directory types are executable, package-related, or plain data blobs.
