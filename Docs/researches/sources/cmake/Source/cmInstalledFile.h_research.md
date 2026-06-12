# Research: sources/cmake/Source/cmInstalledFile.h

## Purpose
Declares the install-file metadata object used to track an installable filename plus arbitrary install properties as compiled generator expressions.

## Important APIs/Data Structures
- `CompiledGeneratorExpressionPtrType` and `ExpressionVectorType` define the ownership model for stored expressions.
- Nested `Property` stores a vector of compiled expressions for one property key.
- Public methods expose name/property mutation and raw property queries.
- Internal state is `Name`, `NameExpression`, and `Properties`.

## Control Flow
The class is a mutable holder. Callers set the name and properties during install-rule construction, then later query the stored expressions or raw textual inputs.

## Dependencies
Depends on `cmGeneratorExpression.h` and forward-declares `cmMakefile`.

## Integration Points
It is part of install-rule metadata rather than script emission itself. The presence of compiled-expression pointers shows it is designed to survive beyond the original parse step.

## Risks
Copy is disabled, so ownership is unique. The API shape makes it easy to confuse stored generator-expression text with evaluated values if downstream code is not careful.

## Test/Build Signals
Coverage should validate property accumulation, deletion, and access to the compiled name expression.
