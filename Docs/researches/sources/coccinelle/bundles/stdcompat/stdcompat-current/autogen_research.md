# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/autogen

## Purpose
`autogen` bootstraps the Autotools and Dune-generated build metadata for `stdcompat`.

## Important APIs/Data Structures
- Commands executed in order:
  `aclocal`
  `automake --add-missing`
  `autoconf`
  `./tools/generate-dune-rules`

## Control Flow
- The script is a straight-line bootstrap sequence.
- It first refreshes macro definitions, then ensures missing Automake helper files exist, then regenerates `configure`, and finally regenerates Dune rules through the project-local generator script.

## Dependencies
- External tools: `aclocal`, `automake`, `autoconf`.
- Local generator `./tools/generate-dune-rules`.

## Integration Points
- Couples the Autotools and Dune worlds instead of treating them as separate maintenance paths.
- Likely used by maintainers when updating generated files that are later checked by the CI drift workflow.

## Risks
- No `set -e` or explicit shell options are present, so failure propagation depends on default shell behavior and command exit handling.
- The script assumes the generator tool path exists and is executable.
- Regeneration with different tool versions can change committed outputs.

## Test/Build Signals
- This is a build-bootstrap signal rather than a runtime test.
- If maintainers run it successfully and commit the results, downstream `configure`, Make, and Dune workflows should stay aligned.
