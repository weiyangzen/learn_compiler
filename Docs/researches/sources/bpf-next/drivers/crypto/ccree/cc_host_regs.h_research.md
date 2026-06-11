# Research: sources/bpf-next/drivers/crypto/ccree/cc_host_regs.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_host_regs.h`
- Purpose: register-offset and bitfield definitions for CryptoCell host-visible blocks: interrupt registers, boot/signature/version registers, host SRAM interface, and peripheral/component IDs.
- Important symbols: `CC_HOST_IRR_REG_OFFSET`, `CC_HOST_IMR_REG_OFFSET`, `CC_HOST_ICR_REG_OFFSET` for interrupt flow; `CC_HOST_BOOT_*` feature bits advertise hardware capabilities; `CC_HOST_REMOVE_INPUT_PINS_*` describe disabled engines; `CC_SRAM_*` defines the host SRAM window.
- Integration role: these macros back `CC_REG(...)` accesses elsewhere, especially request management, PM, and SRAM setup. The driver uses the bit-shift/size pairs to form masks and inspect hardware capability/interrupt status.
- Dependencies: consumed indirectly through driver register-access helpers and through request-manager interrupt decoding.
- Risks: many offsets vary by hardware generation (`*_630` vs `*_712`), so choosing the wrong register path would silently mis-detect hardware capabilities. This file is declarative only; correctness depends on callers pairing the right offset with the right revision logic.
- Study notes: keep the three interrupt registers straight: `IRR` reports status, `IMR` masks, and `ICR` clears. The boot-feature bits are useful for explaining why algorithm registration is revision-gated elsewhere.
