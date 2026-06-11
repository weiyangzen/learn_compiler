## `sources/llvm-project/clang/include/clang/Parse/Parser.h`

**Purpose:** Defines Clang’s central `Parser` interface for C-family languages. This chunk covers top-level parsing, token management, diagnostics/recovery, declarations, C++ classes/templates/expressions, Objective-C, HLSL, OpenACC, and part of OpenMP. Implementations are split across `Parse*.cpp` files, with this header acting as the shared contract between lexical preprocessing, parsing, semantic actions, and code completion.

**Important symbols/configuration:**
- `Parser : CodeCompletionHandler` owns parsing state: `Preprocessor &PP`, current `Token Tok`, `Sema &Actions`, diagnostics, delimiter counts, scope cache, language-extension identifiers, and mode flags such as `SkipFunctionBodies`, `OpenMPDirectiveParsing`, and `OpenACCDirectiveParsing`.
- Token APIs include `ConsumeToken`, `ConsumeAnyToken`, `ConsumeParen/Bracket/Brace`, annotation helpers, lookahead helpers, `UnconsumeToken`, and `cutOffParsing`.
- Scope RAII helpers include `ParseScope`, `MultiParseScope`, `ParseScopeFlags`, `DeclaratorScopeObj`, class/Objective-C context switchers, and OpenACC array-section RAII.
- Late parsing machinery includes `LateParsedDeclaration`, `LateParsedAttribute`, `LateParsedTypeAttribute`, `LateParsedClass`, `LexedMethod`, `LateParsedMethodDeclaration`, and `LateParsedMemberInitializer`.
- Grammar entry points include `ParseFirstTopLevelDecl`, `ParseTopLevelDecl`, `ParseExternalDeclaration`, `ParseDeclaration`, `ParseSimpleDeclaration`, `ParseFunctionDefinition`, `ParseTypeName`, declarator parsing, expression parsing, C++ class/member parsing, Objective-C declarations/expressions/statements, HLSL annotations, OpenACC directives, and OpenMP declarative/executable directives.
- Numerous enums model parser decisions and contexts: `ParsedTemplateKind`, `ParenParseOption`, `TentativeCXXTypeIdContext`, `DeclSpecContext`, `AllowDefiningTypeSpec`, `CastParseKind`, `TypoCorrectionTypeBehavior`, `IfExistsBehavior`, and OpenACC parser result states.

**Dependencies:** This header depends heavily on Clang frontend layers: `clang/Lex/Preprocessor.h`, `clang/Lex/CodeCompletionHandler.h`, `clang/Sema/Sema.h`, `SemaCodeCompletion`, `SemaObjC`, `SemaOpenMP`, parser declaration/specifier types, token caches, diagnostics, AST declaration/expression/statement result wrappers, and LLVM utilities such as `SmallVector`, `ArrayRef`, `PointerIntPair`, `SaveAndRestore`, and OpenMP/OpenACC kind definitions.

**Integration role:** `Parser` is the bridge between token streams and semantic analysis. It consumes tokens from `Preprocessor`, manages syntactic ambiguity and delayed parsing, then delegates semantic construction and validation to `Sema`. It also routes preprocessor code-completion callbacks into parser/sema completion behavior. Late parsing is especially important for C++ class completeness rules, default arguments, member initializers, exception specs, and attributes whose arguments depend on class members.

**Risks / sharp edges:**
- Token consumption is stateful and specialized; using `ConsumeToken` on annotations, delimiters, strings, or code-completion tokens violates invariants.
- Delimiter counters and `AngleBrackets.clear(*this)` are tied to recovery/disambiguation behavior, so changes to consumption paths can break template or bracket recovery.
- C++ ambiguity handling relies on tentative parsing and annotation tokens; small changes can affect expression-vs-type disambiguation.
- Late-parsed token caches must preserve correct scope, access, template, and class context; missed RAII setup can produce incorrect semantic lookup.
- Extension-heavy parsing paths overlap: GNU/MS/C23/C++11 attributes, Objective-C message syntax, lambdas, OpenMP attributes, OpenACC var sections, HLSL annotations, and module annotations all compete for similar tokens.
- Error recovery helpers such as `SkipUntil`, `ExpectAndConsume`, and misplaced-module handling are central; overly broad recovery can hide real syntax errors or desynchronize parsing.

**Study notes:**
- Start with the table of contents in `Parser` to map declarations here to implementation files.
- Understand the low-level token model first: `Tok`, lookahead, annotation tokens, and delimiter-specific consumption.
- Then study declaration parsing: `DeclSpecContext`, `ParseDeclarationSpecifiers`, `ParseDeclaratorInternal`, and `ParseDeclGroup`.
- For C++, focus on delayed class parsing and ambiguity routines such as `TryAnnotateTypeOrScopeToken`, `isCXXTypeId`, `ParseOptionalCXXScopeSpecifier`, and template-id parsing.
- For directive parsing, OpenACC/OpenMP paths are embedded in normal declaration/statement parsing rather than isolated preprocess-only handling.
