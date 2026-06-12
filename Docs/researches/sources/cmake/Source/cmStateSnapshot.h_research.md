# Research: sources/cmake/Source/cmStateSnapshot.h
## Purpose
Declares the per-scope view into `cmState` that CMake uses while executing listfiles and traversing buildsystem directories.

## Important APIs/Data Structures
The class exposes variable definition access, scope raising, listfile tracking, ancestry traversal, snapshot type/unwind state, policy and diagnostic stack APIs, directory access, project-name tracking, package state access, and initialization helpers. `StrictWeakOrder` supports ordered containers of snapshots.

## Control Flow
The header defines the operations a caller can perform on a live scope; the implementation decides how those operations mutate or traverse the underlying linked trees.

## Dependencies
Depends on diagnostics, policies, state types, `cmValue`, string views, and forward declarations for state, directory, and package state classes.

## Integration Points
Used by `cmState`, `cmStateDirectory`, and higher-level execution code to model nested directory, function, macro, include, and policy scopes.

## Risks
The object is a lightweight handle with no ownership of the underlying state, so validity depends on external lifetime discipline. The interface also exposes many mutation points that can affect parent scopes or directory-local data.

## Test/Build Signals
Compile-time signals include comparison helpers and friendship relationships with state internals. Runtime signal depends on exercising every snapshot type and unwind/policy transition.
