# Chunk Research: chunk_2b60c61056e3_0009

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 80803-91133

## Scope

This chunk is a large preprocessed slice of Gecko/Stylo-facing C++ headers inside `stylo.hpp`. It starts in the tail of `nsRestyleHint` bitwise operators, then covers Servo element snapshots, sheet parsing mode, DOM node/content/event infrastructure, observer arrays, error propagation, wrapper caches, mutation observers, node utilities, COM arrays, and HTML collections. It ends immediately after the `nsIHashable` interface from `nsIHashable.h`; the following `nsHashKeys.h`, `PLDHashTable.h`, and hashtable templates are outside this range.

The chunk is mostly declarations plus inline helpers. There are no complete out-of-line implementations, but many inline methods define observable contracts for attribute lookup, node traversal, wrapper preservation, event listener forwarding, error-result cleanup, collection mutation, and state-flag manipulation.

## APIs And Types Defined

- Restyle support:
  - Completes `nsRestyleHint` compound/bitwise helpers for `|=`, `&=`, `~`, `^`, and `^=`.
  - Defines `mozilla::RestyleHintData` with `nsTArray<nsCSSSelector*> mSelectorsForDescendants`.
- Servo snapshot support:
  - `mozilla::ServoAttrSnapshot` stores an `nsAttrName` and `nsAttrValue`.
  - `ServoElementSnapshotFlags` is a bitflag enum with `State`, `Attributes`, and `All`.
  - `ServoElementSnapshot` stores captured flags, attribute snapshots, Servo state, and document/html/chrome booleans. Inline APIs include `HasAttrs`, `HasState`, `AddState`, `GetAttrInfoAt`, `GetParsedAttr`, `IsInChromeDocument`, and `HasAny`.
- CSS parsing:
  - `mozilla::css::SheetParsingMode` defines author/user/agent sheet modes.
- Attribute/child storage:
  - `nsAttrAndChildArray` exposes child insertion/removal/access, attribute lookup, mapped attribute handling, mapped Servo style clearing, compacting, memory measurement, and slot-count packing helpers.
  - Its internal state is an `Impl*` containing attr/child counts, buffer size, mapped attributes, and a raw pointer buffer. The low 10 bits of `mAttrAndChildCount` store attr slot count; upper bits store child count.
- Atom registry:
  - `nsGkAtoms` declares a very large static atom set for DOM tags/attributes, events, CSS/SVG/MathML names, frame type names, accessibility/ARIA names, language names, platform media-feature atoms, and namespace URI atoms.
- DOM/XPCOM interfaces:
  - `nsIDOMNode` declares classic DOM node getters, sibling/child access, clone/remove operations, namespace access, text content access, and node/document-position constants.
  - `nsIDataType`, `nsIVariant`, and `nsIWritableVariant` expose typed variant read/write operations.
  - `nsIDOMEventTarget` exposes event listener registration/removal, dispatch, event-chain hooks, and context lookup.
  - `nsIDOMHTMLCollection`, `nsIHTMLCollection`, `nsIWeakReference`, `nsISupportsWeakReference`, and `nsIHashable` define collection, weak-reference, and hashable COM-style interfaces.
- Node metadata and property storage:
  - `nsNodeInfoManager` owns node-info interning/caching, document/principal references, binding manager reference, and cycle collection hooks.
  - `nsPropertyTable` maps `nsPropertyOwner` plus atom property names to void-pointer property values with optional destructors, transfer, enumeration, delete, unset, and memory measurement operations.
- Observer and COM arrays:
  - `nsAutoTObserverArray<T,N>` and `nsTObserverArray<T>` wrap `AutoTArray` with iterator tracking. Insert/remove/clear operations adjust active iterators.
  - `nsCOMArray_base` and `nsCOMArray<T>` manage refcounted `nsISupports*` arrays with insertion, replacement, append, remove, sorting, adopting, forgetting, traversal, and typed wrappers.
- Error handling:
  - `mozilla::dom::ErrNum` enumerates binding error-message IDs.
  - `dom::StringArrayAppender` appends formatted error arguments and release-asserts if too few string arguments are supplied.
  - `mozilla::binding_danger::TErrorResult<CleanupPolicy>` stores `nsresult` plus union data for message, JS exception, or DOMException state; it supports throwing typed/range/JS/DOM exceptions, suppressing, stealing `nsresult`, setting pending JS exceptions, IPC serialization, and cleanup assertions.
  - `ErrorResult`, `IgnoredErrorResult`, `FastErrorResult`, `OOMReporter`, and `OOMReporterInstantiator` specialize cleanup policy and OOM reporting behavior.
- Event and keyboard forwarding:
  - Defines `nsEventStatus`, `mozilla::EventMessage`, `EventClassID`, `KeyNameIndex`, `CodeNameIndex`, and editor `Command` enums from generated lists.
  - Declares widget event classes, text-range structures, shortcut arrays, and conversion helpers such as `ToChar`/`ToString`.
- JS ID and wrapper cache:
  - `jsid` is represented by tagged `size_t asBits`; inline helpers classify/convert string, int, symbol, void, empty, and GC thing IDs.
  - `nsWrapperCache` stores `JSObject* mWrapper` and flag bits, exposes wrapper get/set/clear/update, preservation/release, tracing, DOM-binding flagging, and custom object flags.
- DOM event target and node/content base classes:
  - `mozilla::dom::EventTarget` inherits `nsIDOMEventTarget` and `nsWrapperCache`, adding WebIDL-style listener APIs, handler getter/setter, owner-global lookup, listener manager access, async-event notification, and APZ awareness.
  - `nsMutationGuard` tracks a static mutation generation counter.
  - `nsINode` is the central node base class. It stores `NodeInfo`, parent/sibling/first-child links, bool flags, subtree root or primary frame, and optional `nsSlots`. It exposes tree traversal, property table access, event target overrides, selector APIs, mutation observer storage, editable/anonymous/shadow/Servo/restyle flags, DOM mutation helpers, WebIDL node operations, event handler accessors, cycle-collection hooks, and many inline namespace/type predicates.
  - `nsIContent` extends `nsINode` for bindable content, attributes, text, focus/accesskey/IME behavior, XBL/shadow insertion points, link/base URI handling, style-rule walking, primary frame access, language lookup, generated-content checks, and anonymous content checks.
- Mutation and node utilities:
  - `CharacterDataChangeInfo` describes text mutation ranges and merge/split detail.
  - `nsIMutationObserver` declares callbacks for character data, attributes, native anonymous child list changes, content insert/remove/append, node destruction, and parent-chain changes.
  - `nsNodeUtils` exposes static notification helpers, animation mutation helpers, clone/adopt operations, user-data traversal/unlinking, template helpers, and `CloneAndAdopt`.

## Control Flow

- `ServoElementSnapshot::AddState` only captures state once: if the snapshot does not already contain `Flags::State`, it writes `mState = aState.ServoValue()` and ORs `Flags::State` into `mContains`.
- `ServoElementSnapshot::GetAttrInfoAt` bounds-checks against `mAttrs.Length()` and returns null `BorrowedAttrInfo` when out of range. `GetParsedAttr` loops over captured attributes, using a faster no-namespace `Equals(localName)` path for `kNameSpaceID_None` and namespace-aware matching otherwise.
- `nsAttrAndChildArray` inline helpers derive child and attribute counts by bit-packing. Child access computes `mBuffer[AttrSlotsSize() + aPos]`; attr-slot helpers multiply the slot index by `sizeof(InternalAttr) / sizeof(void*)`.
- `nsPropertyTable` public `GetProperty`, `SetProperty`, and `UnsetProperty` are thin wrappers over internal methods that distinguish lookup from removal and carry destructor/transfer metadata.
- `nsAutoTObserverArray` mutating methods call `AdjustIterators` or `ClearIterators` so active forward/backward/end-limited iterators continue consistently while observers are added or removed during notification.
- `TErrorResult` centralizes error state transitions. Throwing assigns an error code, error-with-message clears union data then builds message arguments, `MaybeSetPendingException` reports to a JS context only on failure, and `StealNSResult` suppresses stored exception state before returning a public `nsresult`.
- `Nullable<T>` controls flow through `Maybe<T>`: `SetValue` resets and emplaces, default `SetValue()` emplaces if null, and cycle collection traverses/unlinks only when non-null.
- `nsIDOMEventTarget` overloads calculate the `_argc` value for legacy optional `wantsUntrusted` handling and forward to pure virtual 5-argument event listener methods.
- `nsWrapperCache::PreserveWrapper` is a guarded flow: if already preserving it returns; otherwise it obtains cycle-collection support/tracer data, holds JS objects, and sets the preserved wrapper flag.
- `js::DispatchTyped` dispatches based on tagged `jsid` type: string, symbol, or a default path for non-GC/int/void/empty IDs.
- `nsINode` tree traversal helpers are inline depth-first walkers. `GetNextNodeImpl` descends to first child unless told to skip, then scans next siblings while climbing parents until the optional root boundary. `GetPreviousContent` walks previous siblings to their deepest last child, otherwise returns the parent.
- `nsINode::Slots()` lazily creates node slots on first use; mutation observer add/remove methods depend on this slot state.
- `nsIContent::GetLang` walks ancestor content nodes, first checking XML `lang`, then HTML/SVG/XUL unnamespaced `lang`, and returns the first match.
- `nsNodeUtils::ParentChainChanged` checks existing slots and iterates mutation observers with `nsTObserverArray::ForwardIterator` before invoking observer callbacks.
- `nsNodeUtils::Adopt` delegates to `CloneAndAdopt`, then calls `nsMutationGuard::DidMutate()` after a successful clone/adopt flow attempt.

## State And Data Effects

- The chunk declares multiple layers of node state:
  - JS wrapper state in `nsWrapperCache::mWrapper` plus wrapper/reserved flag bits.
  - Node identity and tree state in `nsINode::mNodeInfo`, `mParent`, `mNextSibling`, `mPreviousSibling`, `mFirstChild`, and `mSubtreeRoot`/`mPrimaryFrame`.
  - Node booleans in `nsINode::mBoolFlags`, including document membership, element/content type, selection state, cycle-collection state, directionality, pointer lock, APZ awareness, parser state, hover/style-scope state, and DOM mutation observer possibility.
  - Node wrapper flags beyond `WRAPPER_CACHE_FLAGS_BITS_USED`, including listener manager, properties, anonymous/native anonymous, shadow tree, selector flags, frame needs, chrome-only access, and Servo dirty descendant bits.
  - Optional node slots with mutation observers, child-node list, weak reference, and editable descendant count.
  - Content-specific state flows through virtual implementations for attributes, text, binding/shadow insertion, primary frames, and style rules.
- `nsAttrAndChildArray` stores attributes and children in a compact raw buffer whose layout depends on slot counts; incorrect count updates corrupt both attribute and child indexing.
- `nsNodeInfoManager` caches canonical `NodeInfo` objects and owns document/principal/binding-manager references; its cycle-collection participant controls lifetime.
- `nsPropertyTable` owns arbitrary property payloads through void pointers and destructor callbacks; `UnsetProperty` transfers ownership back to the caller while `DeleteProperty` destroys.
- `nsAutoTObserverArray` and `nsCOMArray` mutate refcounted or observer collections and can trigger AddRef/Release side effects through replacement, append, removal, clear, adopt, or forget paths.
- `TErrorResult` owns a discriminated union not represented by an explicit enum in this slice; the active member is inferred from `mResult`. Correct clearing/suppressing is required before overwriting error state.
- `nsMutationGuard::sGeneration` is global mutation state. `DidMutate` increments it; `Mutated(ignoreCount)` compares against the starting generation.
- `nsGkAtoms` static members are shared global atom pointers; this chunk declares them but does not initialize them.

## Dependencies

- The chunk is a preprocessed composition of many Gecko headers included through `mozilla/ServoBindings.h`, especially `ServoElementSnapshot.h`, `SheetParsingMode.h`, `EffectCompositor.h`, `PseudoElementHashEntry.h`, `dom/Element.h`, `dom/FragmentOrElement.h`, `nsIContent.h`, and `nsINode.h`.
- Core Mozilla infrastructure dependencies include `nsTArray`, `AutoTArray`, `Maybe`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, `nsISupports`, cycle collection participants, `nsresult`, `nsID`, `nsIID`, atoms, string types, JSAPI types, IPC messages, and malloc-size callbacks.
- DOM/style dependencies include `dom::NodeInfo`, `dom::Element`, `BorrowedAttrInfo`, `EventStates`, `nsAttrName`, `nsAttrValue`, `nsMappedAttributes`, `nsHTMLStyleSheet`, `nsRuleWalker`, `nsBindingManager`, `nsIDocument`, `nsIPrincipal`, `nsIFrame`, `nsIEditor`, `nsIPresShell`, `ShadowRoot`, `Animation`, and selector parsing types.
- Event dependencies include generated event, key, physical-key, command, and event-name lists; listener manager classes; widget event classes; event-chain visitors; and WebIDL listener/option types.
- JS wrapper dependencies include `JSObject`, `JSContext`, `JS::Value`, `JS::Handle`, `JS::MutableHandle`, `JSTracer`, `JSString`, `JS::Symbol`, `JS::GCCellPtr`, GC policies, and manual barrier tracing helpers.
- Mutation and cloning dependencies include `nsIMutationObserver`, `nsNodeUtils`, `nsDOMMutationObserver`, `nsCOMArray`, and user-data/property tables.

## Risks And Invariants

- This is not a standalone C++ unit. It starts after the beginning of `nsRestyleHint` helpers and ends inside an include chain before hashtable infrastructure. Syntax and semantic completeness rely on prior and later chunks.
- Bitflag helpers must preserve exact underlying enum conversions. Changing return types or casts can break typed-enum bitwise behavior expected by bindgen.
- `ServoElementSnapshot` has snapshot semantics: state is captured once, attributes are captured by `AddAttrs`, and callers must consult `mContains` before assuming `mState` or `mAttrs` are meaningful.
- `nsAttrAndChildArray` packing is fragile. `mAttrAndChildCount` must keep the low 10 attr-slot bits and high child-count bits consistent with buffer layout.
- `nsWrapperCache` flag allocation depends on `WRAPPER_CACHE_FLAGS_BITS_USED == 2`; `nsINode` has a static assertion that its node flags fit after those two bits.
- `TErrorResult` depends on the invariant that `mResult` identifies which union member is active. Failing to clear union data or suppress/report an error before destruction can trip cleanup assertions or leak JS/DOM exception state.
- `nsAutoTObserverArray` iterator safety depends on every mutating method adjusting active iterators. Bypassing the wrapper and mutating `mArray` directly would invalidate notification traversal.
- `nsCOMArray` owns refcounted `nsISupports*` entries. Replacement/removal/adoption/forget operations must maintain AddRef/Release ownership expectations.
- `nsINode` parent/sibling/child methods assume tree invariants are maintained by virtual insertion/removal implementations. Inline traversal can dereference parent links while walking upward; malformed parent chains would loop or crash.
- `nsINode::RemoveFromParent` assumes `GetParentNode()` is non-null before calling `parent->RemoveChild`; callers must not use it on detached nodes without checking.
- Many methods are virtual interface contracts with implementations outside this chunk. Bindgen sees signatures and inline bodies, but runtime behavior depends on subclass implementations in later Gecko code.
- The huge `nsGkAtoms` declaration block is order- and name-sensitive because many consumers refer to static atom symbols directly.

## Unresolved Cross-Chunk References

- The left side of the `nsRestyleHint` operator sequence, including the enum definition and earlier operators, is before line 80803.
- `ServoElementSnapshot` constructor, destructor, `AddAttrs`, and the semantics of `mIsHTMLElementInHTMLDocument` are declared here but implemented outside this chunk.
- `nsAttrAndChildArray` out-of-line operations such as insertion/removal, mapped attribute uniqueness, mapped Servo style clearing, and compaction are outside this range.
- `nsGkAtoms::AddRefAtoms` and all atom definitions/initializers are external.
- Most DOM, event, wrapper, node, content, mutation, collection, and error methods are declarations only here; implementation details are in corresponding Gecko source files or other preprocessed chunks.
- The event handler accessor list is generated from `EventNameList.h`; this chunk contains the declarations but not the mapping table or handler storage implementation.
- The chunk ends at `nsIHashable`. The subsequent `nsHashKeys.h`, `nsDataHashtable.h`, `PLDHashTable.h`, and hashtable template definitions begin after line 91133 and must be covered by the next chunk.
