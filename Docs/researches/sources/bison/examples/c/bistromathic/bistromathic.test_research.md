# Research: sources/bison/examples/c/bistromathic/bistromathic.test

## Purpose
This script is the acceptance test for the interactive `bistromathic` example. It covers arithmetic behavior, variable/function handling, prompt normalization, parse-debug output, line completion, platform-specific readline quirks, and location reporting when completion interacts with syntax errors.

## Important APIs/Data Structures
Its interfaces are the shared harness functions from `sources/bison/examples/test`, the exported `INPUTRC=/dev/null` environment to stabilize readline behavior, the `strip_prompt` flag negotiated by initial probe runs, and repeated `run` invocations with expected transcript text.

## Control Flow
The script first probes how the local readline implementation echoes prompts and input, adjusting `strip_prompt` or skipping if behavior is too different. It then runs arithmetic scenarios, debug/LAC scenarios, and finally completion-oriented tests that feed literal tabs and expect specific completions or diagnostics.

## Dependencies
It depends on a working `bistromathic` binary, the generic shell harness, and a readline implementation close enough to GNU Readline for the expected transcripts to be meaningful. It also shells out to `uname` and `diff` and intentionally skips on some environments such as MSYS.

## Integration Points
This file integrates with `bistromathic/local.mk` through `TESTS`, with `parse.y` through both evaluator semantics and completion logic, and with the repository-wide `examples/test` harness. It is the most platform-sensitive example test in this work item.

## Risks
The largest risk is environmental brittleness: prompt echo, terminal capabilities, completion beeps, and whitespace padding vary substantially across readline builds and operating systems. That is why the script contains its own skip and normalization logic before asserting exact outputs.

## Test/Build Signals
Its test signals are explicit transcripts: successful arithmetic prompts, expected debug traces under `-p`, completion menus after tab input, and syntax errors with precise caret locations. The early readline probe and possible `SKIP` outcomes are themselves part of the expected control flow.
