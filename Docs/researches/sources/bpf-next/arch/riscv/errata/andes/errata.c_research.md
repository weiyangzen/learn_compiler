# Research: sources/bpf-next/arch/riscv/errata/andes/errata.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/andes/errata.c`
Purpose: Andes errata hook, currently focused on AX45MP IOCP/CMO workaround detection through SBI.

Important symbols/configuration: identifies affected core via `ANDES_AX45MP_MARCHID` and `ANDES_AX45MP_MIMPID`; SBI extension IDs `ANDES_SBI_EXT_ANDES` and `ANDES_SBI_EXT_IOCP_SW_WORKAROUND`; `errata_probe_iocp()` conditionally sets `riscv_cbom_block_size = 1` and calls `riscv_noncoherent_supported()`.

Dependencies/integration: plugged into alternative framework via `andes_errata_patch_func()`, but does not patch instructions yet; relies on SBI, cacheflush/text patching headers, and vendor extension infrastructure.

Risks: uses a `static bool done`, so detection is one-shot; assumes SBI reports workaround applicability correctly. Setting block size to `1` is a workaround signal, not a real cache block geometry.

Study notes: despite the patch hook name, this file is currently more about platform capability/workaround discovery than text patching.
