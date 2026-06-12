# Research: sources/gcc/gcc/m2/gm2-libs/SMathLib0.def

## Purpose

The definition module exposes the public interface for `SMathLib0`, defining the types and procedures other gm2-libs components are expected to import.

## Important APIs/Data Structures

- `pi   = 3.1415926535897932384626433832795028841972;`
- `exp1 = 2.7182818284590452353602874713526624977572;`
- `sqrt`: `PROCEDURE __BUILTIN__ sqrt (x: SHORTREAL) : SHORTREAL ;`
- `exp`: `PROCEDURE exp (x: SHORTREAL) : SHORTREAL ;`
- `ln`: `PROCEDURE ln (x: SHORTREAL) : SHORTREAL ;`
- `sin`: `PROCEDURE __BUILTIN__ sin (x: SHORTREAL) : SHORTREAL ;`
- `cos`: `PROCEDURE __BUILTIN__ cos (x: SHORTREAL) : SHORTREAL ;`
- `tan`: `PROCEDURE tan (x: SHORTREAL) : SHORTREAL ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `sqrt`, `exp`, `ln`, `sin`, `cos`, `tan`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- Some exported operations are compiler-recognized builtins, so integration includes code generation as well as ordinary module imports.
- These procedures represent the language-level math surface for a specific floating-point width, so other numeric libraries can layer higher-level formatting or conversions on top of them.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Builtin procedures indicate compiler-assisted lowering rather than ordinary library calls. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
