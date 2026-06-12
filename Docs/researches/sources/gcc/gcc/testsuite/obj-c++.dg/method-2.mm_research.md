# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-2.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `method-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Test if prior method lookup at method @implementation time is not overly aggressive, leading to methods being found in other classes. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is + (void)setUsesUserKeyEquivalents:(BOOL)flag, + (BOOL)usesUserKeyEquivalents, - (BOOL)validateMenuItem:(id <NSMenuItem>)menuItem.

## Important APIs/data structures
- Objective-C interfaces declared here: NSMenuItem, NSResponder, TestsuiteObject, NSView, SKTGraphicView.
- Objective-C implementations present in the file: time, SKTGraphicView.
- Protocol declarations or protocol names referenced in declarations: NSMenuItem.
- Method signatures that define the ObjC-facing API contract: + (void)setUsesUserKeyEquivalents:(BOOL)flag, + (BOOL)usesUserKeyEquivalents, - (BOOL)validateMenuItem:(id <NSMenuItem>)menuItem, - (void)insertText:(id)insertString, - (void)doCommandBySelector:(SEL)aSelector, - (BOOL)validateMenuItem:(NSMenuItem *)item, - (void)insertText:(NSString *)str.
- Supporting language-level data structures and names: C/C++ aggregate/class names NSString.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, C++ class declarations.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h", "../objc-obj-c++-shared/runtime.h".

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Raw control-flow signals in the source include 1 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (void)setUsesUserKeyEquivalents:(BOOL)flag, + (BOOL)usesUserKeyEquivalents, - (BOOL)validateMenuItem:(id <NSMenuItem>)menuItem, - (void)insertText:(id)insertString, - (void)doCommandBySelector:(SEL)aSelector, - (BOOL)validateMenuItem:(NSMenuItem *)item, and 1 more.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h", "../objc-obj-c++-shared/runtime.h".
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
