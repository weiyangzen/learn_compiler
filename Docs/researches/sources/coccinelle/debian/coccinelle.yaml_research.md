# Research: sources/coccinelle/debian/coccinelle.yaml

## Purpose
Registers Vim-addon metadata for Coccinelle syntax detection and highlighting in Debian/Vim packaging workflows.

## Important APIs/Data Structures
The key YAML fields are `addon`, `description`, and `files`, which names the staged `ftdetect/cocci.vim` and `syntax/cocci.vim` assets.

## Control Flow
Purely declarative; packaging tooling reads the keys and installs or advertises the addon accordingly.

## Dependencies
Depends on the referenced Vim files existing in the staged package and on the packaging stack understanding this metadata schema.

## Integration Points
Connects the main package to editor-support artifacts so installed users get file detection and syntax highlighting for `.cocci` files.

## Risks
Metadata drift is the main issue: renamed or moved Vim files can break addon packaging while the core build still succeeds.

## Test/Build Signals
Packaging-time validation and successful editor-file staging are the main signals.
