# Chunk Research: chunk_6d3f8a152d13_0010

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 91134-100889

## Scope

This chunk is a preprocessed header slice that begins in Mozilla hash-table support and then moves through DOM attribute/node declarations, presentation/style-shell dependencies, and a large part of SpiderMonkey's public `jsapi.h` surface. It contains mostly type declarations, inline wrappers, template containers, callback typedefs, and exported function prototypes. Implementation-heavy behavior is visible only where templates and small RAII helpers are expanded inline.

## APIs and Types

### PLDHash and Gecko hash wrappers

- Defines `PLDHashNumber`, `PLDHashEntryHdr`, `PLDHashTable`, `PLDHashTableOps`, and `PLDHashEntryStub`.
- `PLDHashTable` exposes construction, move assignment, destruction, table metadata (`Capacity`, `EntrySize`, `EntryCount`, `Generation`), lookup/mutation (`Search`, `Add`, `Remove`, `RemoveEntry`, `RawRemove`, `Clear`, `ClearAndPrepareForLength`), sizing hooks, and iterator support.
- `PLDHashTable::Iterator` exposes `Done`, `Get`, `Next`, and `Remove` over live entries. It stores table pointer, start/limit/current entry-store pointers, traversal counters, and removal state.
- Internal hash-table helpers visible in this chunk include free/removed/live entry markers, double-hash helpers, `SearchTable`, `FindFreeEntry`, resizing/shrinking, and copy deletion prevention.
- Defines operation callback typedefs: `PLDHashHashKey`, `PLDHashMatchEntry`, `PLDHashMoveEntry`, `PLDHashClearEntry`, and `PLDHashInitEntry`.

### String, pointer, numeric, and generic hash keys

- Pulls in CRT/string utilities: UTF-16/string duplication and comparison helpers, ASCII case helpers, random string generation, and Unicode case conversion/comparison helpers.
- Declares hash key classes based on `PLDHashEntryHdr`: `nsPtrHashKey`, `nsVoidPtrHashKey`, `nsStringHashKey`, `nsStringCaseInsensitiveHashKey`, `nsCStringHashKey`, `nsUint32HashKey`, `nsUint64HashKey`, `nsFloatHashKey`, `nsISupportsHashKey`, `nsRefPtrHashKey`, `nsClearingPtrHashKey`, `nsFuncPtrHashKey`, `nsIDHashKey`, `nsDepCharHashKey`, `nsCharPtrHashKey`, `nsUnicharPtrHashKey`, `nsHashableHashKey`, and `nsGenericHashKey`.
- Most hash keys define the standard hashtable contract: `KeyType`, `KeyTypePointer`, constructor from key pointer, `GetKey`, `KeyEquals`, `KeyToPointer`, `HashKey`, and `ALLOW_MEMMOVE`.
- Ownership varies by key:
  - pointer hash keys store raw pointer identity;
  - `nsISupportsHashKey` and `nsHashableHashKey` hold `nsCOMPtr`;
  - `nsRefPtrHashKey` holds `RefPtr`;
  - string hash keys copy `nsString`/`nsCString`;
  - `nsCharPtrHashKey` and `nsUnicharPtrHashKey` duplicate C strings and free them in destructors;
  - `nsDepCharHashKey` borrows a `const char*`.

### Hashtable templates

- Defines `nsTHashtable<EntryType>` as a typed wrapper around `PLDHashTable`.
- Public API covers entry lookup, containment, infallible and fallible insertion, removal by key or entry, raw removal, iteration, clearing, shallow/deep size accounting, and element swapping.
- Static operation adapters bridge `PLDHashTableOps` to `EntryType` static methods: `s_HashKey`, `s_MatchEntry`, `s_CopyEntry`, `s_ClearEntry`, `s_InitEntry`.
- Specializes `nsTHashtable<nsPtrHashKey<T>>` via a `detail::VoidPtrHashKey` base to avoid generating one PLD hash operation table per pointer type. It uses reinterpret casts and asserts equal layout.
- Defines `nsBaseHashtableET<KeyClass, DataType>` and `nsBaseHashtable<KeyClass, DataType, UserDataType>`, adding stored value `mData`, `Get`, `GetOrInsert`, `Put`, `Remove`, iteration with `Key`, `UserData`, and `Data`, clearing, sizing, and swapping.
- Defines `nsDataHashtable<KeyClass, DataType>` with `GetAndRemove`, returning `mozilla::Maybe<DataType>`.
- Defines `nsRefPtrHashtable<KeyClass, PtrType>` with refcounted pointer storage and APIs for `Get`, weak get, put from `already_AddRefed`, and remove with ownership transfer.

### DOM nodes, attributes, and attribute maps

- Declares `nsNodeWeakReference` and `nsNodeSupportsWeakRefTearoff`, including XPCOM refcounting and cycle collection metadata.
- Declares `mozilla::dom::FragmentOrElement`, a concrete `nsIContent` base with many virtual DOM/content APIs: child access/mutation, text content, binding/shadow-root relationships, link detection, content destruction, style rule walking, children collection, style-scope flag propagation, cycle collection hooks, and ownership/purple-buffer helpers.
- `FragmentOrElement::nsDOMSlots` stores optional DOM-side state: style declarations, dataset, SMIL override style data, attribute map, binding parent/controllers union, children/class lists, shadow roots, destination insertion points, XBL binding/insertion parent, custom element data, and registered `DOMIntersectionObserver` table.
- Declares directionality support (`Directionality`, recomputation, propagation, text-node direction-change hooks, `dir=auto` reset/set helpers).
- Declares DOM/XPCOM interfaces: `nsIDOMElement`, `nsILinkHandler`, `nsIDOMNodeList`, `nsINodeList`, `nsIAttribute`, `nsIDOMAttr`, `nsIDOMCharacterData`, `nsIDOMText`, and `nsIDOMMozNamedAttrMap`.
- Declares `mozilla::dom::Attr`, a final attribute node implementing `nsIAttribute` and `nsIDOMAttr`, with DOM node forwarding, text/value access, owner element lookup, clone/base URI behavior, JS wrapping, initialization/shutdown, and cycle collection.
- Defines `nsAttrKey` and `nsAttrHashKey` for attribute cache lookup by namespace ID and local atom pointer.
- Declares `nsDOMAttributeMap`, with XPCOM/cycle collection support, named item APIs, namespace-aware item APIs, indexed access, supported-name enumeration, owner document updates, attribute cache management, subtree teardown, JS wrapping, and memory sizing.

### Presentation/style support and weak/static pointers

- Declares `mozilla::RefCounted` and `mozilla::external::AtomicRefCounted` templates, plus `mozilla::WeakPtr`, `SupportsWeakPtr`, and internal `WeakReference`.
- Declares `nsQueryFrame`, `do_QueryFrame`, frame ID enum entries, `mozilla::ArenaObjectID`, and style/pres arena object IDs.
- Defines `StaticAutoPtr` and `StaticRefPtr` with assignment, accessors, forget support for `StaticRefPtr`, and pointer comparison operators.
- Defines style-related enums: `SheetType`, `StyleBackendType`, `FlushType`, and `ChangesToFlush`.
- Declares CSS style sheet binding helpers under `mozilla::dom::CSSStyleSheetBinding`.
- Declares request/content policy interfaces: `nsIRequest`, `nsIContentPolicyBase`, and `nsIContentPolicy`.

### SpiderMonkey range, class, structured clone, principals, and JSAPI

- Defines `mozilla::RangedPtr<T>` and `mozilla::Range<T>`, including range-checked pointer operations, arithmetic, indexing, iteration, conversion to `Span`, and `MakeSpan`.
- Defines `JS::CallArgs` infrastructure (`JSNative`, `CallArgsBase`, `CallArgsFromVp`, `CallArgsFromSp`, `JS_THIS`) for native-call argument access and return-value handling.
- Defines JS character range wrappers: `Latin1Chars`, `Latin1CharsZ`, `UTF8Chars`, `UTF8CharsZ`, `ConstUTF8CharsZ`, `TwoByteChars`, `TwoByteCharsZ`, `ConstCharPtr`, `ConstTwoByteChars`, encoding conversion functions, and `SmallestEncoding`.
- Defines JS class/property operation types and structs: `ObjectOpResult`, `PropertyResult`, many getter/setter/resolve/finalize/trace callback typedefs, `js::ElementAdder`, `ClassOps`, `ClassSpec`, `ClassExtension`, `ObjectOps`, public `JSClassOps`/`JSClass`, internal `js::Class`, conversion helpers, and `ESClass`.
- Defines `JS::GCVector` and rooted vector/hash wrappers (`AutoValueArray`, `AutoVectorRooterBase`, `AutoValueVector`, `AutoIdVector`, `AutoObjectVector`, `AutoHashMapRooter`, `AutoHashSetRooter`, `CustomAutoRooter`, `HandleValueArray`).
- Defines `mozilla::ScopeExit` and `mozilla::BufferList<AllocPolicy>`, including segmented ownership, iterators, write/read, borrowing, moving, and extraction.
- Defines structured-clone public API: clone scopes, transferable ownership/policy, callbacks, `JSStructuredCloneData`, `JSAutoStructuredCloneBuffer`, read/write helpers, and typed-array/string/object structured-clone operations.
- Defines `JSPrincipals`, security callback types, principal hold/drop APIs, trusted principal and serialization callback setup.
- Declares realm prototype accessors, JS-specific refcounted templates, context/runtime lifecycle APIs, request RAII (`JSAutoRequest`), version APIs, `JS::ContextOptions`, compartment callbacks/wrapping, compartment RAII, standard class/prototype lookup, global and lexical environment access, CTypes callbacks, JS allocation APIs, GC callbacks/parameters, external string APIs, stack quota and ID conversion APIs.
- Defines JS property/function specification structs and property descriptor wrappers, then declares object prototype/extensibility/property descriptor/define/has/get/set/delete/enumerate/call/construct APIs through the end of the chunk.

## Control Flow

- `PLDHashTable` control flow is table-state driven: public search/add/remove calls dispatch through the installed `PLDHashTableOps`, use hash-state sentinels (`free`, `removed`, `live`), probe via hash helpers, and may resize/shrink through private helpers.
- `PLDHashTable::Iterator` and the `nsTHashtable` iterator wrappers advance over PLD entries while preserving removal behavior through the base iterator.
- Hashtable insertion flows from high-level `Put`/`PutEntry` to `PLDHashTable::Add`; fallible forms return `nullptr`/`false`, while infallible wrappers abort on OOM.
- `nsTHashtable` move/copy logic uses placement new and destructor calls for non-memmove entries; entries advertising `ALLOW_MEMMOVE` use PLD's move stub.
- `nsBaseHashtable::GetOrInsert` first searches, then creates a default `mData` entry when absent.
- `nsRefPtrHashtable::Remove` forgets the stored `RefPtr` into the caller's output pointer before removing the entry.
- DOM declarations expose virtual override control flow but not implementations. Visible inline methods mostly forward to lower-level `nsINode`, child collections, refcount state, or stored slot fields.
- `WeakPtr` assignment from an object obtains the object's self-referencing weak pointer; destruction of `SupportsWeakPtr` detaches that weak reference.
- `StaticAutoPtr` assignment deletes the previous pointer after replacing it; `StaticRefPtr` addrefs new pointers and releases old pointers.
- `RangedPtr` and `Range` methods enforce range identity and bounds through assertions before pointer arithmetic, dereference, and comparisons.
- `CallArgs` reads arguments from a stack layout where `argv_[-2]` is callee/rval and `argv_[-1]` is `this`/constructing marker.
- `GCVector::trace` iterates elements through `GCPolicy<T>::trace`; `sweep` compacts elements whose policy does not need sweeping.
- `BufferList` write/read/extract control flow is segment-oriented. It fills existing segment capacity, allocates more segments as needed, advances iterators across segments, and uses `ScopeExit` in extraction to restore failure state.
- JSAPI functions are mostly declarations; control flow is external to this chunk. Inline wrappers such as `JS_NumberValue` choose integer vs double representation, and `JS::Call` wrappers delegate to `JS_CallFunction*`.

## State and Ownership

- `PLDHashTable` owns `EntryStore::mEntryStore`, frees it in `EntryStore` destructor, and increments a generation counter on set/destruction. Table state includes operation table, hash shift, entry size/count, removed count, and entry storage.
- Hash entry liveness is encoded in `PLDHashEntryHdr::mKeyHash`: `0` free, `1` removed, `>=2` live.
- Hash key classes have mixed ownership. This is important for bindgen layout and destructor modeling: some entries are trivially pointer-like, some own refcounted pointers, and `nsCharPtrHashKey`/`nsUnicharPtrHashKey` own duplicated heap strings.
- `nsTHashtable` owns a `PLDHashTable`; `nsBaseHashtableET` embeds key state via inheritance and stores `mData` inline.
- `FragmentOrElement` owns `mAttrsAndChildren`; optional DOM state is in slots allocated by `CreateSlots`.
- `nsDOMAttributeMap` holds `nsCOMPtr<Element> mContent` and `AttrCache mAttributeCache`.
- Weak pointer state is refcounted through `RefPtr<WeakReference>` and detaches on owner destruction.
- `StaticAutoPtr` and `StaticRefPtr` are static-storage-oriented raw/refcounted pointer holders, but their internal pointer state is uninitialized by default in this preprocessed slice unless zero-initialized by storage duration.
- JS rooter classes tie local containers/values to `AutoGCRooter` state and must be stack-scoped relative to the owning `JSContext`.
- `JSStructuredCloneData` inherits segment storage from `BufferList` and adds optional callbacks, closure, and transferable ownership policy.
- `JSAutoStructuredCloneBuffer` owns clone data plus version/scope and clears in its destructor.
- `JSPrincipals` contains an atomic refcount and debug token; ownership is externally controlled through hold/drop callbacks.
- `JS::ContextOptions`, `CompartmentCreationOptions`, `CompartmentBehaviors`, and `CompartmentOptions` are configuration state carriers with bitfields/flags and zone/compartment pointers.

## Dependencies

- Core Mozilla dependencies: `mozilla::Move`, `Swap`, `Maybe`, `fallible_t`, `MallocSizeOf`, `HashString`, `HashBytes`, `HashGeneric`, `RefPtr`, `already_AddRefed`, `Span`, `Vector`, `Atomic`, `PodArrayZero`, `OOMReporter`, `ErrorResult`, `KnownNotNull`, and many assertion macros expanded to empty or aborting blocks.
- XPCOM/cycle collection dependencies: `nsISupports`, `nsIWeakReference`, `nsISupportsWeakReference`, `nsCOMPtr`, `nsAutoRefCnt`, `nsCycleCollectingAutoRefCnt`, `nsXPCOMCycleCollectionParticipant`, `nsCycleCollectionTraversalCallback`, `CycleCollectionNoteChild`, `ns_if_addref`, and `NS_ABORT_OOM`.
- DOM dependencies: `nsINode`, `nsIContent`, `nsIDocument`, `nsIURI`, `nsIAtom`, `nsAttrValue`, `NodeInfo`, `ShadowRoot`, `nsXBLBinding`, `nsIHTMLCollection`, `nsTArray`, `nsString`/`nsCString`/`nsAString`/`nsACString`.
- SpiderMonkey dependencies: `JSContext`, `JSRuntime`, `JSObject`, `JSString`, `JSScript`, `JSFunction`, `JSCompartment`, `JS::Value`, handles/rooted/mutable handles, `JSTracer`, `JS::Zone`, `JSProtoKey`, `JSVersion`, `JSType`, `jsid`, `GCPolicy`, `AutoGCRooter`, allocation helpers (`js_free`, `js_delete`), and `js::SystemAllocPolicy`.
- C/C++ library dependencies: `free`, `strdup`, `strcmp`, `memcpy`, `memset`, `std::min`, fixed-width integer types, and pointer/integer casts.

## Risks and Bindgen-Relevant Notes

- This chunk is preprocessed C++ with macros expanded into unusual one-line declarations and empty `do { } while (0)` assertion blocks. Bindgen consumers may need to tolerate macro-expanded noise and synthetic line markers.
- Many classes use private destructors, deleted copy operations, move-only semantics, placement new, and inheritance-based entry layouts. Automatic binding generation may expose unusable constructors/destructors unless filtered.
- `PLDHashEntryHdr::mKeyHash` is private with `PLDHashTable` as friend. Layout is important, but direct field access is intentionally restricted.
- `nsTHashtable<nsPtrHashKey<T>>` relies on identical layout between `nsPtrHashKey<T>` and `detail::VoidPtrHashKey` plus reinterpret casts. This is a deliberate ABI/layout optimization and a potential source of unsafe generated bindings.
- `ALLOW_MEMMOVE` controls whether entry relocation is raw memmove-like or move-construction/destruction. Incorrect modeling can break owned entries.
- `nsFloatHashKey::HashKey` reinterprets a float pointer as `uint32_t*`, relying on bitwise hashing of float representation.
- Pointer hash keys truncate pointer identity to `uint32_t` and shift by two; this is legacy PLD hash behavior and not a stable cross-process hash.
- Several APIs use raw ownership transfer (`already_AddRefed`, `forget`, `take`, `JSStructuredCloneData` move/steal/adopt, `SourceBufferHolder::take`). Bindings must preserve transfer semantics to avoid leaks or double frees.
- JS classes and operation tables contain function pointers with strict layout assertions between public `JSClassOps`/`JSClass` and internal `js::ClassOps`/`js::Class`. Any generated ABI representation must preserve field order and size.
- GC rooter classes rely on stack lifetime and active `JSContext`. Exposing them outside C++ RAII would be unsafe.
- `BufferList::Borrow` returns non-owning segment references while normal `BufferList` owns and frees segments. Ownership flag `mOwning` changes destructor behavior.
- Many JSAPI functions require realm/compartment/request/GC invariants not expressible in signatures.

## Unresolved Cross-Chunk References

- `PLDHashTable` method implementations for construction, assignment, destruction, search/add/remove, resizing, hash computation, and iterator advancement are declared here but defined elsewhere.
- Hash and string helpers such as `mozilla::HashString`, `HashBytes`, `HashGeneric`, `NS_strdup`, `NS_strcmp`, `ToLowerCase`, and case-insensitive comparators are referenced but not implemented in this chunk.
- Core templates and smart pointers (`RefPtr`, `already_AddRefed`, `nsCOMPtr`, `mozilla::Vector`, `Span`, `GCPolicy`, `Rooted`, handles) are assumed from earlier chunks.
- DOM base classes and most virtual implementations (`nsINode`, `nsIContent`, `FragmentOrElement`, `Attr`, `nsDOMAttributeMap`) are outside this slice.
- Cycle collection and XPCOM macros produce declarations here, but actual `QueryInterface`, `AddRef`, `Release`, traversal, unlink, trace, skip, and delete behavior is elsewhere.
- Presentation shell/style declarations continue beyond this chunk through later `nsIPresShell`, `StyleSetHandle`, and related headers.
- Most SpiderMonkey public APIs are only prototypes here. Runtime behavior for context creation, GC, wrapping, compartments, property operations, calls, constructors, structured clone, principals, and standard class initialization is outside the chunk.
- The chunk ends mid-`jsapi.h` after `JS_DefineConstDoubles`; subsequent JSAPI declarations and any closing dependencies are in later chunks.
