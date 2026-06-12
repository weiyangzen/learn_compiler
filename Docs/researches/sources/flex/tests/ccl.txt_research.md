# Research: sources/flex/tests/ccl.txt

## Purpose
This is a dense character-class fixture that exercises named classes, ranges, set subtraction, set addition, case-insensitive classes, and dot-all behavior. It is effectively a mini specification corpus for flex character-class handling.

## Important APIs / Data Structures
The file contains no functions, but each line has a structured `label:payload@label@` pattern. The labels encode expected class operations such as `^alpha`, `a-d`, `a-u+Q`, `ia-c`, and `dot-all-1`.

## Control Flow
A companion scanner typically reads a label, consumes the payload with a specific regular expression, and then checks the trailing sentinel `@label@`. Multi-line sections such as `dot-all-1` force tests that span embedded newlines.

## Dependencies
The fixture depends on an external scanner with rules keyed to each label. Its semantics are defined by those rule names and by flex character-class parsing.

## Integration Points
This file integrates with tests of regex compiler correctness rather than runtime API shape. It is especially valuable for verifying that generated scanners interpret class algebra and case-folding consistently.

## Risks
Because expectations are encoded indirectly in the payload format, the file can become hard to maintain without the corresponding scanner. A broken scanner may fail in many ways here, making diagnosis noisier than with smaller fixtures.

## Test / Build Signals
A successful run proves character classes, set operators, and multiline matching behave as intended for all labeled cases. Failures often reveal regressions in regex parsing rather than in the scanner runtime itself.
