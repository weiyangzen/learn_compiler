# Research: sources/bpf-next/drivers/android/binder/defs.rs

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/defs.rs`
- Purpose: Rust-side Binder constants and ABI-safe wrapper types around C UAPI structs.
- Important symbols:
  - `pub_no_prefix!` re-exports many `BR_*`, `BC_*`, flag, and transaction constants from generated kernel/UAPI names.
  - `decl_wrapper!` defines `#[repr(transparent)]` `MaybeUninit` wrappers for UAPI structs while preserving padding bytes.
  - Wrapped types include `FlatBinderObject`, `BinderFdObject`, `BinderBufferObject`, `BinderTransactionData`, `BinderWriteRead`, `BinderFreezeInfo`, `ExtendedError`, and others.
  - Helpers: `BinderVersion::current`, `BinderTransactionData::with_buffers_size`, `BinderTransactionDataSecctx::tr_data`, `ExtendedError::new`.
- Dependencies visible here: kernel Rust transmute traits (`AsBytes`, `FromBytes`) and Binder UAPI types/constants.
- Integration role:
  - This is the ABI boundary layer for the Rust Binder code. It keeps kernel Rust code from directly manipulating raw generated UAPI structs while still preserving exact layout and padding.
- Risks:
  - The wrappers assume the underlying UAPI types are safe for bytewise transfer and zero-init; if that assumption changes upstream, the abstraction becomes fragile.
  - `MaybeUninit` is used specifically to preserve padding, so accidental APIs that normalize or reinitialize padding could break ioctl/usercopy compatibility.
- Study notes:
  - This file is mostly infrastructure, but it is critical for correctness: Binder object serialization is binary ABI, so preserving exact bytes matters as much as field values.
