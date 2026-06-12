# Research: sources/gcc/gcc/m2/lang-specs.h

## Purpose
Defines the GCC `default_compilers` spec fragments that tell the driver how to preprocess and compile GNU Modula-2 source and preprocessed output.

## Important APIs/Data Structures
The key macros are `M2CPP`, which wraps the integrated-preprocessor behavior, and `MDMMD`, which adds dependency-generation options. The file then contributes `.mod` and `.m2i` entries to GCC's compiler-spec table, mapping them to the synthetic languages `@modula-2` and `@modula-2-cpp-output`.

## Control Flow
The spec strings encode three modes noted in comments: preprocessing only, integrated-preprocessor compilation, and consumption of preprocessed Modula-2. For `.mod` inputs, the driver invokes `cc1gm2` with `M2CPP` and optionally assembler invocation. For `.m2i` inputs, it invokes `cc1gm2` with `-fpreprocessed` and fixed module/definition suffix expectations.

## Dependencies
Depends on GCC spec-string expansion, `cc1gm2`, common `%()` option groups like `cpp_unique_options` and `invoke_as`, and on driver hooks such as [gm2spec.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/gm2spec.cc).

## Integration Points
This is the declarative companion to `gm2spec.cc`: the specs define command templates, while the driver hook rewrites arguments and link libraries around them. It also integrates Modula-2 with GCC's standard dependency-generation and save-temps behaviors.

## Risks
Spec strings are dense and easy to break with small syntax mistakes. The preprocessing behavior tries to mimic integrated GCC conventions while still routing through gm2-specific options, so drift between the spec and driver logic is a real maintenance risk.

## Test/Build Signals
Build signal is successful registration of `.mod` and `.m2i` in the GCC driver. Useful validation includes `-E`, `-M`, `-MM`, `-save-temps`, `-fsyntax-only`, and mixed-source command lines to ensure the emitted `cc1gm2` invocations match expectations.
