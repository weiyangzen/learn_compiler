# Research: sources/bpf-next/include/uapi/linux/cryptouser.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cryptouser.h`
Purpose: netlink configuration/reporting ABI for kernel crypto algorithms. Important symbols: message types `CRYPTO_MSG_*`, attribute enum `crypto_attr_type_t`, `struct crypto_user_alg`, per-algorithm report structs (`crypto_report_*`), deprecated stats structs, and `CRYPTO_REPORT_MAXSIZE`. Dependencies/integration: generic-netlink-style payload definitions used to enumerate, add, delete, or query crypto algorithms and their capabilities. Risks/study notes: the enum unusually defines `CRYPTOCFGA_MAX` inside the enum block, so consumers should rely on the provided macro rather than assume style consistency; several stats interfaces are explicitly deprecated and should not be used for new code.
