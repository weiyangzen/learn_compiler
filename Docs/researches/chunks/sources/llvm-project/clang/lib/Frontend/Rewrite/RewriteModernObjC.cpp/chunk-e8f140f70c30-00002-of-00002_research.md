## `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp`

This chunk implements Objective-C modern ABI rewriting support by emitting C/LLVM-facing metadata strings and rewriting ivar references into explicit offset-based C expressions. It is guarded by `#endif // CLANG_ENABLE_OBJC_REWRITER`, so this is part of Clang’s optional Objective-C rewriter path.

Important symbols and behavior:

- `RewriteObjCProtocolMetaData`
  - Emits protocol metadata once per canonical protocol using `ObjCSynthesizedProtocols`.
  - Recursively emits referenced/super protocols before the current protocol.
  - Separates required/optional and instance/class methods.
  - Emits method type arrays, protocol reference lists, method lists, property lists, and root `_protocol_t` objects.
  - Uses `_OBJC_PROTOCOL_*` and `_OBJC_LABEL_PROTOCOL_$_*` symbols.

- `RewriteObjCClassMetaData`
  - Emits metadata for each implemented Objective-C class.
  - Rejects legacy implicit interfaces in modern ABI rewriting.
  - Collects named ivars, instance methods, synthesized property accessors, class methods, referenced protocols, and properties.
  - Emits ivar lists, method lists, protocol lists, property lists, `_class_ro_t`, metaclass `_class_t`, and class `_class_t`.
  - Tracks non-lazy classes through `DefinedNonLazyClasses`.

- `RewriteMetaDataIntoBuffer`
  - Top-level metadata emission driver for implemented classes and categories.
  - Emits class metadata, setup hooks, category metadata, setup hooks, class lists, category lists, and non-lazy lists.
  - Uses Mach-O Objective-C sections such as `__DATA, __objc_classlist` and `__DATA, __objc_catlist`.
  - Also supports Microsoft-style section allocation when `LangOpts.MicrosoftExt` is enabled.

- `RewriteObjCCategoryImplDecl`
  - Emits metadata for Objective-C category implementations.
  - Finds the matching category declaration from the class interface.
  - Emits category instance/class methods, property accessor methods, protocol references, properties, and category root metadata.
  - Tracks non-lazy categories.

- `RewriteObjCIvarRefExpr`
  - Rewrites Objective-C ivar references into explicit pointer arithmetic using runtime ivar offset symbols.
  - Rewrites the base expression first with replacements disabled.
  - Emits offset symbol references using either bitfield group offsets or internal ivar names.
  - Converts object pointer base to `char *`, adds the ivar offset, casts to the ivar type pointer, then dereferences.
  - Handles bitfield ivars by dereferencing a grouped record and then selecting the bitfield member.
  - Has special handling for anonymous record ivar types using `decltype(((Foo_IMPL*)0)->bar)`-style typing.

Key dependencies visible in the chunk:

- Clang AST types: `ASTContext`, `ObjCProtocolDecl`, `ObjCImplementationDecl`, `ObjCCategoryImplDecl`, `ObjCInterfaceDecl`, `ObjCIvarDecl`, `ObjCMethodDecl`, `ObjCPropertyDecl`, `Expr`, `Stmt`, `RecordDecl`, `FieldDecl`.
- Rewriter-local state: `ObjCSynthesizedProtocols`, `ObjCSynthesizedStructs`, `ClassImplementation`, `CategoryImplementation`, `DefinedNonLazyClasses`, `DefinedNonLazyCategories`, `ReferencedIvars`, `MethodInternalNames`.
- Metadata emit helpers: `WriteModernMetadataDeclarations`, `Write_method_list_t_initializer`, `Write_protocol_list_initializer`, `Write_prop_list_t_initializer`, `Write__class_ro_t_initializer`, `Write_class_t`, `Write_category_t`, `Write__ivar_list_t_initializer`.
- LLVM helpers: `llvm::utostr`, `llvm::Log2_32`, `llvm_unreachable`, `SmallVector`.

Integration role:

This code bridges Clang Objective-C AST declarations into generated C constructs that model Objective-C runtime metadata for the modern ABI. It is responsible for producing symbols and sections expected by the Objective-C runtime/linker, while also lowering source-level ivar access into plain C pointer arithmetic against generated ivar-offset globals.

Risks and sharp edges:

- Metadata is assembled by string concatenation, so naming, escaping, section spelling, and comma placement are fragile.
- Ivar alignment uses `Context->getTypeAlign(IVQT)/8` and has a visible FIXME noting host-vs-target alignment concerns.
- Several paths assume declarations exist, using `assert`, e.g. ivar lookup and implicit interface rejection.
- Protocol synthesis deduplication depends on canonical declarations; incorrect canonicalization would cause duplicate or missing metadata.
- Property accessor inclusion differs between classes and categories: class metadata checks `mustSynthesizeSetterGetterMethod`, while category metadata pushes available accessors directly.
- `RewriteObjCIvarRefExpr` constructs synthetic AST nodes manually, which is sensitive to type correctness, value categories, and source ranges.
- Anonymous record ivar handling is complex and likely ABI-sensitive.

Study notes:

- Start with `RewriteMetaDataIntoBuffer`; it shows the overall emission order.
- Then follow class/category/protocol-specific emitters to understand how Objective-C declarations become runtime metadata.
- `RewriteObjCIvarRefExpr` is separate from metadata emission: it rewrites actual expression use sites to consume the ivar-offset symbols produced elsewhere.
- Pay attention to `LangOpts.MicrosoftExt`; this chunk has parallel section-allocation behavior for Microsoft extensions alongside Mach-O-style attributes.
