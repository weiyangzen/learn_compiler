# Research: sources/gcc/gcc/d/dmd/objc.h

## Purpose
Declares the Objective-C interop model used by the D front-end: selectors, Objective-C class/function metadata, and an abstract policy interface for platform-specific Objective-C semantic behavior.

## Important APIs/data structures
`ObjcSelector` stores selector text, length, and parameter count, with `_init` and `create`. `ObjcClassDeclaration` tracks metaclass/external/root-class metadata and method lists. `ObjcFuncDeclaration` stores selector information, an injected selector parameter, and optionality. Abstract class `Objc` defines the semantic contract for attaching Objective-C behavior to classes, interfaces, methods, selectors, metaclasses, and symbol collection.

## Control flow
Initialization calls `Objc::_init` and `ObjcSelector::_init`. Semantic analysis then asks an `Objc` implementation to classify declarations, create selectors, enforce linkage/virtuality/optional rules, build synthetic selector parameters, and populate Objective-C class/method collections.

## Dependencies
Uses `root/dsystem.h` and `arraytypes.h`, and forward-declares aggregate/class/function/interface/scope-related types.

## Integration points
Bridges parser/semantic declarations to Objective-C ABI-specific policy. `target.h` exposes `TargetObjC.supported`, which likely gates whether an `Objc` implementation is active. The injected selector parameter and method lists also connect to backend lowering.

## Risks
The header defines an abstract interface with many required semantics, so partial implementations can break interop in non-obvious ways. Objective-C optionality, metaclass relationships, and selector generation are all platform-runtime sensitive.

## Test/build signals
Signals include successful selector generation, correct Objective-C method/class metadata population, and target-dependent acceptance or rejection of Objective-C constructs.
