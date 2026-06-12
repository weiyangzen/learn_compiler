# Chunk Research: chunk_99a141ff8212_0012

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 110512-119872

## Scope

This chunk is a preprocessed slice of Mozilla/Stylo C++ headers embedded in the bindgen test fixture. It starts mid-`pixman.h`, moves through `nsRegion.h`, `Units.h`, most of `nsIPresShell.h`, font and timer/string helper declarations, `FramePropertyTable.h`, thread utility templates, style coordinate primitives, and ends inside `jsfriendapi.h` while expanding `js.msg`.

## APIs And Types

The opening section exposes Pixman drawing and geometry APIs under Mozilla-prefixed symbols:

- floating transform operations such as `_moz_pixman_f_transform_multiply`, scale/rotate/translate initialization and application, bounds checks, and identity initialization;
- repeat/filter/operator enums: `pixman_repeat_t`, `pixman_filter_t`, `pixman_op_t`;
- 16-bit and 32-bit region structs and operations, including init/fini, copy, intersect, union, subtract, inverse, containment, rectangle iteration, extents, reset, clear, and self-check;
- image creation/configuration APIs for solid fills, gradients, bit images, transforms, repeat/filter settings, alpha maps, component alpha, accessors, indexed images, raw data, format inspection, compositing, fill rectangles/boxes, glyph cache operations, and trapezoid/triangle rasterization.

`nsRegion` wraps `pixman_region32_t` in an RAII C++ class. Constructors initialize or copy a Pixman region, move operations transfer the raw `pixman_region32_t`, and the destructor calls `_moz_pixman_region32_fini`. Public operations include boolean region algebra (`And`, `Or`, `Xor`, `Sub`), containment/intersection queries, translation, inflation/scaling/transform declarations, simplification declarations, string conversion, edge visitation, bounds and area, and rectangle iteration. `RectIterator` stores the Pixman rectangle array returned by `_moz_pixman_region32_rectangles` and filters the special single empty rectangle case.

`mozilla::gfx::BaseIntRegion` and `IntRegionTyped<units>` provide typed wrappers around `nsRegion`. They convert typed integer rectangles/points/margins to untyped `nsRect`/`nsPoint`/`nsMargin`, forward all region algebra and query operations to `mImpl`, and enforce pixel unit tags through `static_assert(IsPixel<units>::value)`. `Units.h` then defines pixel unit tags and many coordinate, point, size, rect, margin, region, scale factor, and matrix typedefs for CSS, layout device, layer, render target, screen, parent layer, and desktop coordinate spaces.

`nsIPresShell` dominates the middle of the chunk. It is an abstract interface/state holder for presentation shell lifecycle, frame allocation, document/style/frame manager access, reflow, flushing, scrolling, selection, event dispatch, painting, rendering, pointer capture, resolution handling, refresh observers, visibility tracking, style sheet notifications, and memory accounting. Inline helpers manage frame arena allocation/freeing, flush predicates, refresh observer routing, canvas background color, painting flags, and many boolean state flags. The class also declares static capture/pointer APIs and stores core state such as `mDocument`, `mPresContext`, `mStyleSet`, `mFrameConstructor`, `mViewManager`, `mFrameArena`, `mSelection`, `mFrameManager`, `mReflowContinueTimer`, weak frame lists, `mResolution`, flush flags, font-size-inflation settings, and static `gCaptureInfo`.

Font-related APIs include `FontFamilyName`, `FontFamilyList`, OpenType feature constants, `gfxFontFeature`, `gfxAlternateValue`, reference-counted `gfxFontFeatureValueSet`, `gfxFontVariation`, and `nsFont`. The code covers generic family classification, family-list stringification and case-insensitive containment, font feature/alternate hash storage, and the large value object for font style, variant, weight, stretch, size, feature settings, variation settings, and language override.

Timer, observer, string, widget, and frame-property APIs appear as supporting declarations. `nsIObserver`, `nsITimerCallback`, and `nsITimer` are XPCOM-style abstract interfaces with generated `COMTypeInfo` IID declarations. `nsCRT` wraps NSPR string functions (`PL_strcmp`, `PL_strncmp`, `PL_strcasecmp`, etc.) and ASCII classification helpers. `nsIWidgetListener` declares window, paint, composite, resize, activation, and event callbacks. `mozilla::FramePropertyTable` defines typed frame property descriptors, value storage, destructor callbacks, has/get/set/remove/delete operations, cache fields for the last frame/entry, and `FrameProperties`/`ConstFrameProperties` facade classes.

`nsThreadUtils.h` contributes thread and runnable utilities:

- XPCOM interfaces for cancelable, idle, incremental, named, runnable, event target, thread manager, and thread objects;
- `mozilla::IndexSequence` and `mozilla::Tuple` templates used to unpack stored method arguments;
- thread creation and dispatch functions (`NS_NewThread`, `NS_NewNamedThread`, `NS_DispatchToMainThread`, `NS_ProcessNextEvent`, etc.);
- refcounted base classes `IdlePeriod`, `Runnable`, `CancelableRunnable`, and `IncrementalRunnable`;
- `NS_NewRunnableFunction` and a family of `NewRunnableMethod` templates, including owning/non-owning and cancelable/non-cancelable variants;
- parameter-storage adapter templates that decide whether runnable arguments are copied, referenced, moved, stored as `RefPtr`, or passed as raw pointers;
- `nsRevocableEventPtr`, `nsThreadPoolNaming`, `nsAutoLowPriorityIO`, and `NS_SetMainThread`.

The tail begins style constants and value containers. `nsStyleConsts.h` supplies strongly typed CSS/layout enums such as basic shape, box alignment/orientation/packing/sizing, clear/float, geometry box, fill rule, hyphenation, display type, and grid track breadth. `nsStyleCoord` defines `nsStyleUnit`, `nsStyleUnion`, a refcounted `Calc` value, and APIs for scalar CSS values. Inline methods manage units, conversion predicates, getters, reference-counted calc ownership, copy/reset semantics, and side/corner arrays via `nsStyleSides` and `nsStyleCorners`.

The final part enters SpiderMonkey friend APIs. It declares JS engine internals and helper functions for object/prototype operations, telemetry callbacks, gray GC tracing, dump/debug utilities, source hooks, weak map tracing, shadow object/string layout access, reserved slot accessors, string flattening/copying helpers, recursion-limit checks, code coverage/profiling APIs, DOM callbacks, cross-compartment wrapper nuking filters, DOM proxy expando metadata, and date helpers. It ends while expanding the `JSErrNum` enum from `js.msg`.

## Control Flow

Most code in this chunk is declarations or inline forwarding logic rather than standalone algorithms. Important visible control-flow patterns are:

- `nsRegion` region algebra dispatches directly to Pixman C functions; `Xor` is implemented as `(A - B) union (B - A)` through two temporary `nsRegion` objects.
- `nsRegion::Copy(nsRect)` clears the Pixman region for empty rectangles and otherwise resets from a converted `pixman_box32_t`.
- `BaseIntRegion` mirrors `nsRegion` control flow but converts typed geometry before forwarding and converts results back to typed rectangles or regions.
- `nsIPresShell::FlushPendingNotifications` first calls `NeedFlush`; only if needed does it call the virtual `DoFlushPendingNotifications`. `NeedFlush` combines explicit style/layout flags, display-level flush requests, throttled animation flushes, and `mInFlush`.
- `nsIPresShell` allocation helpers always record allocation/free events and skip arena freeing while `mIsDestroying` is true.
- `FontFamilyName::AppendToString` switches on family type; `Convert` maps known generic names to enum values and otherwise returns an unquoted named family.
- `FontFamilyList` scans arrays for first/default generics, may move the first non-cursive/fantasy generic to the front, serializes comma-separated family lists, and performs case-insensitive named-family containment checks.
- `FramePropertyTable` public templates reinterpret typed property values to and from `void*`, then call internal untyped methods. `PropertyValue::DestroyValueFor` chooses either a value-only destructor or a frame-aware destructor.
- Runnable method templates store receiver, member function pointer, and typed argument storage; `Run` checks that the receiver still exists before applying stored arguments through tuple index expansion. `Cancel`/`Revoke` null the receiver.
- `nsStyleCoord::Reset` releases `Calc` pointers only for `eStyleUnit_Calc`; `InitWithValue` increments calc references when copying calc values.
- JS friend inline helpers often reinterpret public opaque JS pointers into `js::shadow` structs to read fields or slots directly; setters use barriers when existing or new slot values are GC things.

## State And Ownership

State ownership is concentrated in wrapper and interface objects:

- Pixman regions are manually initialized/finalized; `nsRegion` owns `pixman_region32_t mImpl` and must maintain Pixman lifetime discipline across copy, move, assignment, and destruction.
- `nsRegion::Impl() const` returns a non-const pointer through `const_cast`, so logically const methods may call Pixman APIs requiring mutable pointers.
- `BaseIntRegion` owns an `nsRegion mImpl`, while `IntRegionTyped` adds only type tagging and conversion helpers.
- `nsIPresShell` owns or references many long-lived layout objects through `nsCOMPtr`, `RefPtr`, raw pointers, weak pointers, static capture records, bitfields, and timer/frame lists. The chunk shows interface state but not constructor/destructor implementations.
- `gfxFontFeatureValueSet`, `nsStyleCoord::Calc`, and runnable base classes use Mozilla reference-counting macros expanded into visible `AddRef`/`Release` methods.
- `FramePropertyTable` stores arbitrary per-frame values in `void*` slots, sometimes embedding small values by `memcpy` into pointer-sized storage. `PropertyValue` can also encode an array through a special `!mProperty && mValue` representation.
- Runnable method helpers distinguish owning receivers (`RefPtr<ClassType>`) from non-owning receivers (`ClassType*`), with revocation clearing the stored receiver.
- `nsStyleCoord` owns calc values through refcounted pointers in `mValue.mPointer`; scalar units store integers or floats in the union.
- JS friend APIs expose shadow-layout reads that depend on SpiderMonkey object/string memory layout remaining compatible with the declared `shadow` structs.

## Dependencies

This chunk depends heavily on prior declarations from earlier chunks:

- Mozilla foundational types: `nscoord`, `nsresult`, `nsRect`, `nsPoint`, `nsSize`, `nsMargin`, `nsCString`, `nsString`, `nsAString`, `nsACString`, `nsTArray`, `AutoTArray`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, `Maybe`, `WeakPtr`, `Atomic`, `MallocSizeOf`, `TimeStamp`, `FalseType`, `TrueType`, `EnableIf`, `Conditional`, `Forward`, `Move`, type traits, and assertion/crash macros.
- Pixman scalar and geometry types defined before the chunk: `pixman_bool_t`, `pixman_fixed_t`, `pixman_color_t`, `pixman_point_fixed_t`, `pixman_line_fixed_t`, `pixman_transform_t`, and opaque `pixman_image_t`.
- Layout/frame/event/style classes forward declared or defined elsewhere: `nsIFrame`, `nsIDocument`, `nsIContent`, `nsPresContext`, `nsViewManager`, `nsView`, `nsFrameManager`, `nsFrameSelection`, `nsCSSFrameConstructor`, `nsIScrollableFrame`, `nsDisplayList`, `nsDisplayListBuilder`, `WidgetEvent`, `WidgetGUIEvent`, `WidgetPointerEvent`, `EventStates`, `StyleSheet`, and related DOM/layers/gfx types.
- NSPR and XPCOM support: `PRUint32`, `PRIntn`, `PRThread`, `PRIntervalTime`, `PL_str*` functions, `nsIID`, generated `COMTypeInfo`, and `nsISupports`.
- SpiderMonkey public and private types: `JSContext`, `JSObject`, `JSString`, `JSAtom`, `JSLinearString`, `JSFlatString`, `JSScript`, `JSCompartment`, `JSPrincipals`, `JS::Value`, `JS::Handle*`, `JS::MutableHandle*`, `JS::Zone`, `JS::AutoCheckCannotGC`, `JS::AutoIdVector`, `JS::RootingContext`, `JSNative`, `js::Class`, `js::ClassOps`, `FreeOp`, and GC tracing types.

## Risks And Bindgen-Relevant Notes

- This is a preprocessed fixture with many `#line` transitions and macro expansions. Bindgen consumers must preserve source location mapping while ignoring preprocessor-only artifacts such as empty `do { } while (0)` assertion remnants.
- `nsRegion` exposes a non-trivial C++ RAII wrapper around a C struct; copy/move constructors and destructor are visible, but many member implementations are only declared. Bindgen may need to decide whether to generate opaque bindings rather than attempting safe value semantics.
- Pixman region/image/glyph APIs use raw pointers, manual lifetime, and mutable out-parameters. Incorrect nullability or ownership assumptions would be risky.
- `FramePropertyTable::ReinterpretHelper` stores small values in `void*` using `memcpy` and asserts only on size. This is intentionally low-level and not type-safe at the ABI boundary.
- Runnable method templates are complex variadic C++11 code with SFINAE, member-function traits, smart-pointer detection, and tuple/index-sequence expansion. These templates are difficult for binding generators and are not direct C ABI surfaces.
- `nsStyleCoord` uses a tagged union plus refcounted pointer ownership. Copy/reset ordering matters: resetting a calc unit releases the pointer, and initializing/copying a calc unit adds a reference.
- JS friend APIs intentionally pierce opaque JS engine abstractions with `reinterpret_cast` into `shadow` structs. These are layout-sensitive, version-coupled declarations and high risk for external consumers.
- Many abstract XPCOM interfaces expose pure virtual methods and generated IID constants. Bindgen output must handle virtual classes, inheritance, and hidden visibility attributes conservatively.
- The chunk ends mid-enum expansion of `JSErrNum`, so any report or parser treating this chunk alone as syntactically complete would be wrong.

## Unresolved Cross-Chunk References

- The chunk starts after earlier Pixman transform/vector/type declarations; complete Pixman struct definitions and fixed-point helpers must be resolved from previous chunks.
- Several `nsRegion` methods are declared but not defined here: pixel conversion, inflation, area, scaling, transforms, simplification, edge visitation, string conversion, containment for another region, and rectangle intersection.
- `nsIPresShell` constructor, most virtual implementations, static storage definitions, and helper implementations such as `SetNeedStyleFlush`, refresh observer internals, font-size inflation recomputation, pointer capture maps, and mouse capture state are outside this chunk.
- `FramePropertyTable` internal methods (`SetInternal`, `GetInternal`, `RemoveInternal`, `DeleteInternal`, `DeleteAllForEntry`, `DeleteAllFor`, `DeleteAll`) are declared but not implemented in the visible range.
- Thread utility base methods (`Runnable::Run`, `Cancel`, `SetDeadline`, `GetName`, dispatch functions, thread creation functions) are declarations only.
- `nsStyleCoord`, `nsStyleSides`, and `nsStyleCorners` have many non-inline constructors/operators/getters/setters declared here but implemented elsewhere.
- The SpiderMonkey friend API declarations depend on prior JS public headers and continue past the chunk; the `JSErrNum` enum is incomplete at line 119872.
