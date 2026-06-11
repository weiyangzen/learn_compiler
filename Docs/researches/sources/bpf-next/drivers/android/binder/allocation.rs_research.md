# Research: sources/bpf-next/drivers/android/binder/allocation.rs

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/allocation.rs`
- Purpose: Rust-side representation of Binder transaction buffer allocations, including in-buffer read/write helpers, per-allocation metadata, fd translation, and cleanup on drop.
- Important symbols:
  - `AllocationInfo`: stores offsets table range, target node, oneway serialization node, clear-on-free flag, and embedded file list.
  - `Allocation`: live allocated buffer with `copy_into`, `read`, `write`, `fill_zero`, `keep_alive`, and metadata setters.
  - `Drop for Allocation`: performs Binder object cleanup, finishes pending oneway sequencing, deferred fd close, optional zeroing, and raw buffer free.
  - `AllocationView`: bounded view used to safely access only a prefix of the allocation; includes `transfer_binder_object` and `cleanup_object`.
  - `BinderObject` / `BinderObjectRef`: typed decoding for serialized Binder objects, with `type_to_size` validation and union-backed dispatch.
  - `TranslatedFds` and `FdsCloseOnFree`: stage target fd reservations and finalize them via `fd_install`.
- Dependencies visible here: kernel Rust APIs (`UserSliceReader`, `FileDescriptorReservation`, `Arc`, `ARef`, `AsBytes`/`FromBytes`), Binder domain types (`NodeRef`, `Process`, `DeferredFdCloser`, constants in `defs.rs`), and UAPI binder object structs.
- Integration role:
  - This is the Rust equivalent of the C-side transaction buffer lifecycle logic: it tracks which embedded Binder objects/fds require cleanup and converts remote file references into installed target-process fds.
  - `transfer_binder_object` mirrors C binder/handle rewriting by either returning the node pointer directly to the owner process or inserting/updating a handle in a different process.
- Risks:
  - Cleanup correctness depends on `offsets` accurately describing all embedded objects; bad metadata could leak refs or miss decrements.
  - `Drop` contains behavioral side effects, including deferred fd close and node notification release, so accidental moves/ownership mistakes would be costly.
  - `read_from_inner` relies on type-tag validation to make the `union` safe; any mismatch here would invalidate later unsafe accesses.
- Study notes:
  - Compare `cleanup_object` and `transfer_binder_object` against the C driver’s `binder_transaction_buffer_release` and `binder_translate_*` helpers; they model the same semantics in a more typed style.
  - `NewAllocation` exists purely to distinguish “construction in progress” from “committed allocation”, which is a useful Rust pattern for error-heavy transaction setup.
