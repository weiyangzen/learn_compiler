# Research: sources/automake/PLANS/texi/drop-split-info-files.txt

## Purpose
This note records the rationale for dropping split Info files in Automake 2.0.

## Important APIs/data structures
- The feature under discussion is Automake's Texinfo rule behavior for generating split versus unsplit Info output.
- The document is a decision note rather than executable code; its data is the reasoning about memory-era legacy, bug references, and user transparency.

## Control flow
The argument is linear: split Info files originally existed for efficiency and memory constraints, those constraints no longer matter on modern systems, split output can cause corner-case problems, and the removal should be transparent for most users except CI or scripts that explicitly assume split artifacts.

## Dependencies
- Conceptually depends on Texinfo output conventions and Automake-generated documentation rules.
- References historical bug reports and discussions in the Texinfo ecosystem.

## Integration points
This plan informs future `texi` rule simplification inside Automake and sets expectations for build scripts that scan generated Info files.

## Risks
- Some CI systems or custom packaging scripts may depend on split output filenames and will need adjustment.
- If documentation tooling still encounters large-memory constraints in niche environments, the removed feature cannot be re-enabled piecemeal.

## Test/build signals
- Expected signals are transparent `make info` behavior for package developers and absence of regressions in documentation install/dist rules after rule simplification.
