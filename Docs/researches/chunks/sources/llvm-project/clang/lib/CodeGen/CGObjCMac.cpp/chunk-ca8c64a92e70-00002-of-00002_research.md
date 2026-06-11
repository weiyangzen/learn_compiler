## `sources/llvm-project/clang/lib/CodeGen/CGObjCMac.cpp`

This chunk implements much of Clang’s Darwin Objective-C non-fragile ABI code generation. It defines LLVM IR structure types for Objective-C runtime metadata, emits class/category/protocol/method/ivar metadata globals, handles selector/class references, and lowers non-fragile Objective-C message sends, ivar access, GC assignment helpers, synchronization, and exceptions.

Important symbols and behavior:

- `ObjCNonFragileABITypesHelper` builds LLVM types for non-fragile ABI records:
  - `_method_list_t`, `_protocol_t`, `_protocol_list_t`
  - `_ivar_t`, `_ivar_list_t`
  - `_class_ro_t`, `_class_t`, `_category_t`
  - `_message_ref_t`, `_super_message_ref_t`
  - `_objc_typeinfo`
- `FinishNonFragileABIModule()` emits module-level class/category lists into Objective-C runtime sections and calls `EmitImageInfo()`.
- `AddModuleClassList()` creates private arrays of metadata pointers in Mach-O `__DATA` sections and marks them compiler-used.
- `GenerateClass()` emits metaclass and class metadata, including:
  - class flags such as root, hidden, ARC, MRC weak ivars, C++ destructors, exception class
  - `_class_ro_t` via `BuildClassRoTInitializer()`
  - `_class_t` via `BuildClassObject()`
  - non-lazy class registration for `+load` or `ObjCNonLazyClassAttr`
- `GenerateCategory()` emits `_category_t` metadata, excluding direct methods and skipping entirely empty categories.
- `GetOrEmitProtocol()` emits `_protocol_t` definitions, required/optional method lists, property lists, extended method types, and protocol-list registration globals.
- `EmitProtocolList()` emits protocol reference arrays with a count plus null terminator.
- `emitMethodList()` and `emitMethodConstant()` build method-list metadata and optionally pointer-authenticate method implementation pointers.
- `EmitIvarList()`, `EmitIvarOffsetVar()`, and `EmitIvarOffset()` produce ivar metadata and runtime-patchable or constant ivar offsets.
- `GenerateMessageSend()` chooses vtable-dispatch fixup messaging or normal `objc_msgSend` lowering based on `isVTableDispatchedSelector()`.
- `GenerateMessageSendSuper()` constructs an `objc_super` temporary and emits super dispatch.
- `EmitSelectorAddr()` emits selector-reference globals in `__objc_selrefs`.
- `EmitClassRef*()`, `EmitSuperClassRef()`, and `EmitMetaClassRef()` emit class reference globals in Objective-C metadata sections.
- GC-related helpers lower assignments/reads to runtime calls such as `objc_assign_ivar`, `objc_assign_weak`, `objc_assign_global`, and collectable memmove.
- Exception helpers emit Objective-C EH type metadata and lower `@try`, `@catch`, and `@throw`.
- `CreateMacObjCRuntime()` selects fragile vs non-fragile Mac runtime implementations.
- `getObjCDirectMethodCallee()` exposes direct-method callee lookup for external clients such as Swift.

Key dependencies visible in the chunk:

- LLVM IR APIs: `llvm::GlobalVariable`, `llvm::StructType`, `llvm::ArrayType`, `llvm::Constant`, `llvm::FunctionCallee`, linkage, sections, visibility, COMDATs.
- Clang CodeGen infrastructure: `CodeGenModule`, `CodeGenFunction`, `ConstantInitBuilder`, `ConstantArrayBuilder`, `Address`, `RValue`, `CallArgList`.
- Clang AST Objective-C declarations: `ObjCImplementationDecl`, `ObjCInterfaceDecl`, `ObjCCategoryImplDecl`, `ObjCProtocolDecl`, `ObjCMethodDecl`, `ObjCIvarDecl`.
- Target/runtime configuration:
  - `ObjCRuntime`
  - Mach-O vs COFF checks
  - deployment target checks for `_objc_empty_vtable`
  - DLL import/export attributes
  - pointer-auth schemas from `CodeGenOptions::PointerAuth`
  - ARC/GC language options

Integration role:

This file is a central bridge between Clang’s Objective-C AST and Darwin Objective-C runtime ABI metadata. The emitted globals and sections are consumed by the Apple Objective-C runtime and linker. The code also integrates ABI decisions into expression lowering, especially message dispatch, ivar access, class references, selector references, GC barriers, and exception handling.

Risks and sharp edges:

- ABI layout correctness is critical. Comments note known FIXME areas, including target-specific setjmp buffer size and the missing 64-bit `reserved` field in `_class_ro_t`.
- Section names, linkage, visibility, and COMDAT behavior vary by object format; Mach-O and COFF paths have separate assumptions.
- Pointer authentication is selectively applied to class, superclass, method-list, method implementation, class-ro, and EH vtable pointers. Incorrect schema use would be ABI- or runtime-breaking.
- `GetClassGlobal()` replaces an existing global if the type differs, which is powerful but risky if assumptions about uses are wrong.
- Empty categories are intentionally not emitted; behavior depends on accurately detecting method/protocol/property metadata absence.
- Direct Objective-C methods are excluded from runtime method lists, so this code must remain aligned with direct-method dispatch semantics elsewhere.
- Vtable dispatch uses a hardcoded selector whitelist in mixed mode and special fixup message refs; changes here affect call ABI and runtime interposition behavior.
- Ivar offset globals may be constant when layout is statically known, intentionally crashing if runtime patching is attempted.
- Several paths assert AST/runtime invariants rather than recovering, appropriate for compiler internals but important when studying failure modes.

Study notes:

- Start with the metadata flow: `GenerateClass()` -> `BuildClassRoTInitializer()` -> `BuildClassObject()` -> module lists in `FinishNonFragileABIModule()`.
- Compare class, category, and protocol emission: each builds runtime structs with `ConstantInitBuilder`, then places globals into ABI-specific sections.
- Track how Objective-C runtime names are converted into symbol names such as `_OBJC_CLASS_$_`, `_OBJC_METACLASS_$_`, `_OBJC_PROTOCOL_$_`, and `OBJC_IVAR_$_`.
- Watch the distinction between runtime metadata references and definitions: many helpers create external placeholders first, then later fill initializers.
- For message sends, study `isVTableDispatchedSelector()`, `EmitVTableMessageSend()`, and fallback `EmitMessageSend()` together.
- For ABI-sensitive learning, pay close attention to alignment, section placement, linkage, visibility, and pointer authentication calls.
