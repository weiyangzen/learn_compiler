# Research: sources/cmake/sgconfig.yml

## Purpose

This YAML file points ast-grep to rule, test, and utility directories inside the CMake source tree.

## Important APIs/Data Structures

Important top-level keys include `ruleDirs`, `testConfigs`, `utilDirs`.

## Control Flow

Consumers read this file declaratively: GitLab CI or ast-grep interprets the top-level keys and then schedules jobs or scans directories accordingly.

## Dependencies

Dependencies are the external system that consumes the YAML schema, such as GitLab CI runners, Docker, or ast-grep.

## Integration Points

It integrates this subtree with external automation rather than with OCaml modules directly.

## Risks

Schema drift, renamed directories, or unavailable container and tool references can leave the file syntactically valid but operationally broken.

## Test/Build Signals

Build and test signals come from the stages, jobs, or configured test directories named in the document.
