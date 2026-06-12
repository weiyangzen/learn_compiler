# Research: sources/bison/etc/bench.pl.in

## Purpose
This Perl script builds benchmark grammars, compiles the generated parsers, and runs timing comparisons across Bison directive combinations. It is an internal experimentation tool for comparing parser features such as push parsing or C++ variants.

## Important APIs/Data Structures
The main interfaces are global options like `$bench`, `$grammar`, `$iterations`, and directive accumulators, plus helper subs such as `directives`, `generate_grammar_calc`, `generate_grammar_list`, `generate_grammar_triangular`, `compile`, `bench_with_timethese`, `bench_with_gbenchmark`, and the small recursive-descent parser built from `parse_expr`, `parse_term`, `parse_fact`, and `parse_dir`.

## Control Flow
Execution begins in `getopt`, creates a numbered `benches/NNN` directory, records tool selections, then either dispatches a predefined benchmark (`push`, `variant`) or runs `bench($grammar, @ARGV)`. Directive expressions are tokenized and parsed into combinations, grammar text is synthesized, the chosen Bison/compiler toolchain is invoked, and timings are collected either with Perl timing logic or Google Benchmark mode.

## Dependencies
It depends on Perl core modules such as `Getopt::Long`, on an available Bison executable (`$ENV{BISON}` or the built test binary), on C or C++ compilers, and optionally on Google Benchmark. The generated benchmark grammars also assume normal Bison directives like `%define`, `%skeleton`, and `%code` are accepted by the selected parser generator.

## Integration Points
The script integrates with Bison's build tree through `@abs_top_builddir@/tests/bison`, with the benchmark directory layout under `benches/`, and with generated grammars that mirror parser features used elsewhere in the repository. Its directive parser also makes it a convenient bridge between command-line benchmark requests and concrete Bison input files.

## Risks
The directive grammar is compact but easy to break if new directive forms are introduced without updating `parse_dir`. Toolchain assumptions are another risk: a flag can compile but fail at link or runtime, which is why the script keeps explicit compile/run phases and a separate Google Benchmark path.

## Test/Build Signals
Build and test signals are procedural rather than declarative: successful benchmark directories, generated grammars, compiler invocations, and timing output are the observable products. The predefined `push` and `variant` benches indicate the parser features this script is expected to stress.
