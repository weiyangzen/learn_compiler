## `sources/bpf-next/rust/kernel/rbtree.rs`
- Purpose: safe-ish Rust wrapper over kernel C red-black trees for owned `(K, V)` storage, with insertion/replacement, lookup, removal, iterators, entry API, and bidirectional cursors.
- Important symbols: `RBTree<K,V>`, `RBTreeNodeReservation`, `RBTreeNode`, `Entry`/`VacantEntry`/`OccupiedEntry`, `Cursor`/`CursorMut`, `Iter`/`IterMut`, internal `Node<K,V>` and `RawVacantEntry`; key operations are built on `bindings::rb_*`, `container_of!`, `KBox`, `Flags`, and `K: Ord`.
- Integration/risk/study notes: integration is tightly coupled to Linux `rb_node` layout and ownership handoff between Rust and C links; most correctness lives in unsafe invariants around node provenance, cursor validity after erase/replace, and not mutating keys in-place. Study `raw_entry`, `find_best_match`, `Drop`, and cursor removal paths first.

## `sources/bpf-next/rust/kernel/regulator.rs`
- Purpose: typestate wrapper for kernel regulator consumers, modeling enabled/disabled states and devres-managed “enable at bind time” helpers.
- Important symbols: `Regulator<State>`, `Enabled`, `Disabled`, `RegulatorState`, `IsEnabled`, transition methods `try_into_enabled`/`try_into_disabled`, helpers `devm_enable` and `devm_enable_optional`, plus `Voltage(i32)`.
- Integration/risk/study notes: depends on `device::Device`, `bindings::regulator_*`, and `ManuallyDrop` to transfer ownership across state transitions without double `put`; major risk is state/refcount mismatch causing unbalanced `regulator_disable`/`regulator_put`. `IsEnabled` is implemented only for `Disabled`, so `is_enabled()` is available for handles that do not own an enable ref, not for `Enabled`.

## `sources/bpf-next/rust/kernel/revocable.rs`
- Purpose: wrapper for objects whose accessibility can be revoked at runtime, using RCU to keep pre-existing readers alive until grace period completion.
- Important symbols: `Revocable<T>`, `RevocableGuard<'_, T>`, `try_access`, `try_access_with_guard`, `try_access_with`, `revoke`, `revoke_nosync`, `PinnedDrop`; storage uses `Opaque<T>` plus `AtomicBool`.
- Integration/risk/study notes: depends on `sync::rcu` and `bindings::synchronize_rcu`; correctness hinges on `is_available` plus RCU read-side critical sections. Relaxed atomics are intentional but subtle; callers must not sleep while holding access guards, and `revoke_nosync` is unsafe because concurrent readers would cause use-after-free.

## `sources/bpf-next/rust/kernel/safety.rs`
- Purpose: single macro for runtime-checking unsafe preconditions in debug-assert builds.
- Important symbols: `unsafe_precondition_assert!` expands to `core::debug_assert!`, with optional custom formatting through `prelude::fmt!`.
- Integration/risk/study notes: zero runtime effect outside `CONFIG_RUST_DEBUG_ASSERTIONS`; useful for documenting unsafe-call contracts close to dereferences/indexing. It is diagnostic only, not a substitute for enforcing soundness.

## `sources/bpf-next/rust/kernel/scatterlist.rs`
- Purpose: safe wrappers for DMA scatter-gather tables, including owned Rust-built tables and borrowed views of C-managed `sg_table`s.
- Important symbols: `SGEntry`, `SGTable<Borrowed>`, `SGTable<Owned<P>>`, `Owned<P>`, `RawSGTable`, `DmaMappedSgt`, `SGTableIter`; owned construction uses `page::AsPageIter`, `VmallocPageIter`, `Devres`, and `dma_map_sgtable`.
- Integration/risk/study notes: depends heavily on `bindings::sg_*`, DMA mapping APIs, and device binding state. Drop order is critical: unmap DMA, free `sg_table`, then release backing pages. Borrowed iteration does not guarantee DMA mapping persists if the bound device is later unbound.

## `sources/bpf-next/rust/kernel/security.rs`
- Purpose: thin wrappers around LSM hooks for Binder security decisions plus an owned security-context handle.
- Important symbols: `binder_set_context_mgr`, `binder_transaction`, `binder_transfer_binder`, `binder_transfer_file`, and `SecurityCtx` with `from_secid`, `as_bytes`, `Drop`.
- Integration/risk/study notes: direct FFI to `security_*` hooks with Rust lifetime/refcount wrappers (`Credential`, `File`) supplying validity. `SecurityCtx` owns an `lsm_context` that must be released exactly once; null context pointer with zero length is handled explicitly.

## `sources/bpf-next/rust/kernel/seq_file.rs`
- Purpose: minimal seq_file wrapper to let Rust code format into kernel seq files using standard formatting syntax.
- Important symbols: `SeqFile::from_raw`, `SeqFile::call_printf`, and exported `seq_print!` macro.
- Integration/risk/study notes: depends on `bindings::seq_printf` and `%pA` formatting of `fmt::Arguments`; `NotThreadSafe` intentionally prevents `Send`. Safety is mostly about exclusive thread access to the underlying `struct seq_file`.

## `sources/bpf-next/rust/kernel/sizes.rs`
- Purpose: exposes Linux `SZ_*` constants as top-level `usize` constants and as associated constants for `u32`, `u64`, and `usize`.
- Important symbols: macro `define_sizes!`, generated `SZ_1K` through `SZ_2G`, and trait `SizeConstants`.
- Integration/risk/study notes: values are sourced from `bindings::$name`; compile-time `assert!` in impls ensures target type can represent each constant. This is mostly a typed convenience layer for driver address arithmetic.

## `sources/bpf-next/rust/kernel/soc.rs`
- Purpose: wrapper for `soc_device_register` / `soc_device_unregister`, exposing sysfs SoC identity attributes.
- Important symbols: `Attributes`, internal `BuiltAttributes`, `Registration::new`, `PinnedDrop`; attribute strings are stored as `CString` and converted to raw C pointers.
- Integration/risk/study notes: pinning matters because C keeps pointers into the backing `CString`s; `Registration` owns both backing storage and returned `soc_device*`. Main risk is lifetime invalidation if attribute backing moved or dropped before unregister, which the pinned layout is designed to prevent.

## `sources/bpf-next/rust/kernel/std_vendor.rs`
- Purpose: vendored kernel-adapted `dbg!` macro using `pr_info!` instead of std I/O.
- Important symbols: `dbg!()` no-arg form, single-expression form, and tuple-expansion form.
- Integration/risk/study notes: behavior intentionally mirrors std’s lifetime-preserving `match` pattern and moves values by default. Suitable for transient debugging only; output format is not stable and should not be committed as production logging.

## `sources/bpf-next/rust/kernel/str.rs`
- Purpose: core string utilities for kernel Rust: byte strings (`BStr`), C-string extensions, owned `CString`, raw formatters, boolean parsing helpers, and related macros/tests.
- Important symbols: `BStr`, `b_str!`, `CStrExt`, `c_str!`, `CString`, `RawFormatter`, `Formatter`, `NullTerminatedFormatter`, `kstrtobool`, `kstrtobool_bytes`; includes KUnit tests for display/debug behavior.
- Integration/risk/study notes: many APIs rely on layout assumptions between `CStr` and `[u8]`, and on maintaining “exactly one trailing NUL” invariants for `CString`. `CString::try_from_fmt` uses a measure-then-write pass and explicitly rejects interior NULs; formatter types are useful for FFI buffers but differ on overflow behavior.

## `sources/bpf-next/rust/kernel/str/parse_int.rs`
- Purpose: integer parsing trait for `BStr` inputs, including optional sign and kernel-style radix prefixes.
- Important symbols: `ParseInt`, sealed `private::FromStrRadix`, helper `strip_radix`, macro `impl_parse_int!` for signed/unsigned fixed-width and pointer-sized integers.
- Integration/risk/study notes: accepts `0x`/`0o`/`0b` and leading-zero octal semantics to match kernel expectations. Negative parsing routes through `u64` then `from_u64_negated`, so boundary handling is explicit; all parse failures collapse to `EINVAL`.

## `sources/bpf-next/rust/kernel/sync.rs`
- Purpose: synchronization module root that re-exports lock, refcount, RCU, completion, and related primitives, plus lockdep key support.
- Important symbols: reexports (`Arc`, `ARef`, `Completion`, `Mutex`, `SpinLock`, etc.), `LockClassKey`, `static_lock_class!`, and `optional_name!`.
- Integration/risk/study notes: `LockClassKey` wraps `lockdep_register_key` / `lockdep_unregister_key` and requires pinning because lockdep stores raw addresses. Static keys must never be dropped; dynamic keys need normal pinned-drop lifecycle.

## `sources/bpf-next/rust/kernel/sync/arc.rs`
- Purpose: kernel-native `Arc`/`UniqueArc`/`ArcBorrow` built on kernel `Refcount` and `KBox`, without weak refs and with pinned object semantics.
- Important symbols: `Arc<T>`, `ArcInner<T>`, `UniqueArc<T>`, `ArcBorrow<'a, T>`, `into_raw`/`from_raw`, `into_unique_or_drop`, `ForeignOwnable` impls, in-place init traits, and conversions between owned/borrowed forms.
- Integration/risk/study notes: core dependency is kernel `Refcount`; correctness depends on `ArcInner::container_of` layout math for DSTs and on never fabricating mutable access except via uniqueness. `into_unique_or_drop` is a notable optimization path that consumes one ref and succeeds only when it was the last one.

## `sources/bpf-next/rust/kernel/sync/arc/std_vendor.rs`
- Purpose: vendored `Arc<dyn Any + Send + Sync>::downcast` support for the kernel `Arc`.
- Important symbols: `downcast<T>(self) -> Result<Arc<T>, Self>`.
- Integration/risk/study notes: implementation is small but depends on `Arc` pointer layout and `Any::is::<T>()`; after the type check it casts `self.ptr` to `ArcInner<T>` and `forget`s the original wrapper.

## `sources/bpf-next/rust/kernel/sync/aref.rs`
- Purpose: generic Rust smart pointer for C-style “always refcounted” objects whose refcount already lives inside the object.
- Important symbols: unsafe trait `AlwaysRefCounted`, smart pointer `ARef<T>`, `from_raw`, `into_raw`, `Clone`, `From<&T>`, `Drop`.
- Integration/risk/study notes: this is the bridge for existing `get_`/`put_` patterns without wrapping them in a second Rust refcount. Soundness is entirely delegated to `AlwaysRefCounted` implementers: every instance must truly be refcounted, and `dec_ref` must free on final put.

## `sources/bpf-next/rust/kernel/sync/atomic.rs`
- Purpose: main LKMM-oriented atomic API, exposing typed atomics, order markers, RMW operations, pointer/raw helpers, and `AtomicFlag`.
- Important symbols: `Atomic<T>`, unsafe traits `AtomicType` and `AtomicAdd`, helpers `atomic_load`/`atomic_store`/`xchg`/`cmpxchg`, and wrapper `AtomicFlag`; operation availability is trait-gated by internal atomic op traits.
- Integration/risk/study notes: explicitly avoids Rust std atomics in favor of Linux semantics and C-compatible access. Soundness depends on round-trip transmutability between `T` and `T::Repr`, plus LKMM race rules when using `from_ptr`. The architecture-specific `Flag` layout is a notable compatibility hack.

## `sources/bpf-next/rust/kernel/sync/atomic/internal.rs`
- Purpose: low-level implementation layer mapping Rust atomic traits to concrete C binding calls for `atomic_t`, `atomic64_t`, and helper types (`i8`, `i16`, pointer).
- Important symbols: sealed `AtomicImpl`, `AtomicRepr<T>`, op traits `AtomicBasicOps`, `AtomicExchangeOps`, `AtomicArithmeticOps`, and macro machinery `declare_and_impl_atomic_methods!`.
- Integration/risk/study notes: this file is the ABI bridge: generated methods call exact `bindings::atomic_*` / `atomic64_*` / custom byte/ptr helpers. It hard-requires `CONFIG_ARCH_SUPPORTS_ATOMIC_RMW` for current `i8`/`i16`/pointer support, so config is part of the correctness envelope.

## `sources/bpf-next/rust/kernel/sync/atomic/ordering.rs`
- Purpose: type-level memory ordering markers matching LKMM, used as generic parameters instead of runtime enums.
- Important symbols: `Relaxed`, `Acquire`, `Release`, `Full`, internal `OrderingType`, and trait families `Ordering`, `AcquireOrRelaxed`, `ReleaseOrRelaxed`.
- Integration/risk/study notes: this file carries the API contract for which operations accept which orderings; misuse is prevented at compile time by trait bounds. Semantics are Linux-kernel, not Rust std atomic semantics.

## `sources/bpf-next/rust/kernel/sync/atomic/predefine.rs`
- Purpose: predefined `AtomicType`/`AtomicAdd` impls for primitive scalars, pointers, pointer-sized ints, and tests validating the public API.
- Important symbols: impls for `bool`, integer types, raw pointers, `isize_atomic_repr` cfg split, and KUnit tests covering load/store, xchg, cmpxchg, arithmetic, bool, ptr, and `AtomicFlag`.
- Integration/risk/study notes: compile-time `static_assert!`s lock in size/alignment assumptions; pointer-sized repr selection depends on `CONFIG_64BIT` or test target width. Tests are valuable for understanding intended semantics and supported surface.

## `sources/bpf-next/rust/kernel/sync/barrier.rs`
- Purpose: exposes compiler and SMP memory barriers with Linux semantics.
- Important symbols: internal `barrier()`, public `smp_mb`, `smp_wmb`, `smp_rmb`.
- Integration/risk/study notes: `cfg!(CONFIG_SMP)` selects between true hardware barriers and compiler-only barriers on UP builds. This is a thin wrapper layer, but ordering assumptions elsewhere depend on using these rather than Rust/std primitives.

## `sources/bpf-next/rust/kernel/sync/completion.rs`
- Purpose: pinned wrapper around `struct completion` for one-to-many task notification.
- Important symbols: `Completion::new`, `complete_all`, `wait_for_completion`; type stores `Opaque<bindings::completion>`.
- Integration/risk/study notes: direct binding to kernel completion primitives, intended for task/workqueue synchronization. API surface here is intentionally small: only init, wake-all, and blocking wait are exposed in this excerpt.
