# Research: sources/bcc/src/cc/bcc_usdt.h

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bcc_usdt.h`
- Purpose: C ABI for USDT probe discovery, enabling, semaphore handling, argument decoding, and uprobe enumeration.
- Important symbols/configuration: opaque constructors `bcc_usdt_new_frompid` / `bcc_usdt_new_frompath`; metadata structs `bcc_usdt`, `bcc_usdt_location`, and `bcc_usdt_argument`; argument validity bitmask flags like `BCC_USDT_ARGUMENT_DEREF_OFFSET` and `BCC_USDT_ARGUMENT_BASE_REGISTER_NAME`.
- Dependencies/integration: this is declaration-only here; it defines the interface expected by the rest of BCC and language bindings for USDT probe activation and argument code generation (`bcc_usdt_genargs`, arg CType queries).
- Risks: ownership/lifetime of returned strings and opaque handles is not described in this file; the fully-specified probe APIs indicate multiple matching modes that callers must use consistently.
- Study notes: `BCC_USDT_HAS_FULLY_SPECIFIED_PROBE` is a capability macro for bindings; the API distinguishes probe metadata enumeration from probe enablement and semaphore adjustment.
