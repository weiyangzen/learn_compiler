# Research: sources/gcc/gcc/m2/target-independent/readme.txt

## Purpose
Documents why the `m2/target-independent` directory exists: it stores target-independent documentation copies used when Python 3 is unavailable during the build.

## Important APIs/data structures
- No APIs or data structures.
- The important artifact is the policy statement that these files simplify `maintainer-scripts/update_web_docs_git` include-path handling.

## Control flow
- No executable control flow.
- The text describes a build/documentation fallback path: prefer generated docs when Python is available, otherwise use checked-in copies from this directory.

## Dependencies
- Conceptually depends on the build system and documentation generation scripts, especially those that would otherwise require Python 3.

## Integration points
- Serves as human-facing documentation for maintainers working with Modula-2 docs.
- Explains the relationship between this directory and the web-doc update tooling.

## Risks
- Because this is only a short note, the actual fallback rules live elsewhere; if the scripts change, this file can become stale.
- The description is narrow and does not explain synchronization procedures for the copied docs.

## Test/build signals
- Build signal is indirect: documentation builds should still succeed or degrade gracefully when Python 3 is absent.
- There is no executable content to test in this file itself.
