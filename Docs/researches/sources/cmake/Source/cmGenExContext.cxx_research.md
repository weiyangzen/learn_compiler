# Research: sources/cmake/Source/cmGenExContext.cxx

## Purpose
Implements the small runtime context object passed through generator-expression evaluation.

## Important APIs/Data Structures
- `cm::GenEx::Context` stores `LG`, `Config`, and `Language`.
- `SetCMP0189` overrides policy state locally.
- `GetCMP0189` returns the explicit override if present or falls back to `cmLocalGenerator::GetPolicyStatus`.

## Control Flow
- Construction simply stores the evaluation environment.
- Policy lookup is lazy: call sites may override CMP0189 once, and later evaluation checks consult the local override before the parent local generator.

## Dependencies
- Uses `cmLocalGenerator`, `cmPolicies`, and `cm::optional`.

## Integration Points
- Consumed by generator-expression evaluators and by `cm::GenEx::Evaluation`.
- Provides a compact way to thread configuration, language, and policy state through multiple evaluator layers.

## Risks
- Context lifetime assumes `LG` outlives evaluation.
- Policy overrides are selective; if future evaluation needs more per-context policy customization, this file becomes a likely extension point.

## Test/Build Signals
- Tests should confirm default policy lookup and explicit CMP0189 override behavior.
- Build sensitivity is very low.
