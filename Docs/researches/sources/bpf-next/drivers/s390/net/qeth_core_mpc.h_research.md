# Research: sources/bpf-next/drivers/s390/net/qeth_core_mpc.h

Source group: `group-003162-47c7de70848c`
Grouped report: `Docs/researches/groups/group-003162-47c7de70848c_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_core_mpc.h`
- Purpose: protocol definition header for qeth’s MPC/IPA control plane. It defines wire-visible enums, capability bits, packed command/reply structures, byte-offset macros for template patching, and helper predicates for capability checks and protocol identification.
- Important symbols/configuration: key enums include card/link types, IPA commands, IPA function bits, return codes, setadapter/setassist/diagnostic/VNICC/bridgeport subcommands, and isolation modes. Core protocol structs include `struct qeth_ipa_caps`, `struct qeth_ipacmd_hdr`, `struct qeth_ipa_cmd`, `struct qeth_ipacmd_setassparms`, `struct qeth_ipacmd_setadpparms`, `struct qeth_ipacmd_diagass`, `struct qeth_ipacmd_vnicc`, `struct qeth_ipacmd_setbridgeport`, and local-address notification payloads. Offset macros like `QETH_ULP_ENABLE_*`, `QETH_IDX_ACT_*`, `QETH_PDU_HEADER_SEQ_NO()`, `PDU_ENCAPSULATION()`, and `IS_IPA()` are critical for patching/decoding the static blobs from `qeth_core_mpc.c`.
- Dependencies: relies on s390 UAPI/kernel protocol definitions from `asm/qeth.h`, plus Ethernet and IPv6 UAPI headers. This is the protocol vocabulary consumed by both the core implementation and discipline-specific code.
- Integration role: it is the ABI boundary between software structures and device-control messages. `qeth_core_main.c` builds nearly every control exchange by combining these structs/enums/macros with the static byte templates from `qeth_core_mpc.c`.
- Risks: this file is highly layout-sensitive. Nearly every struct is packed, and many macros perform raw pointer arithmetic into byte buffers, so endianness, size, and offset assumptions must stay synchronized with hardware specs and the static templates. Several return-code values are reused across command families, so correct interpretation depends on command context.
- Study notes: read it in layers: capability bits and command enums first, then the packed IPA payload structs, then the template-offset macros at the bottom. `PDU_ENCAPSULATION()` and `IS_IPA()` are especially worth understanding because much of reply decoding in the core depends on them.
