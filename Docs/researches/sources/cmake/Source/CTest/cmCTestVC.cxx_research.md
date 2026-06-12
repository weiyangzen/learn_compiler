# Research: sources/cmake/Source/CTest/cmCTestVC.cxx

## Purpose
Implements the shared base behavior for version-control integrations used by CTest update handling. It provides process launching, logging, revision bookkeeping, and XML helpers while leaving VCS-specific operations virtual.

## Important APIs/Data Structures
- `SetCommandLineTool`, `SetSourceDirectory`, `InitialCheckout`, `Cleanup`, `Update`, `UpdateVersionOverride`, and `UpdateVersionOnly` expose the main VCS lifecycle hooks.
- `RunChild` and `RunUpdateCommand` are the process-execution helpers that log command lines and invoke `cmUVProcessChain` through inherited process utilities.
- `WriteXML` and `WriteXMLEntry` provide shared XML/reporting support based on `Revision`, `File`, and `PathStatus` data.

## Control Flow
- The constructor initializes path-status counters and a placeholder `Unknown` revision object used when subclasses cannot provide metadata.
- `Update` performs the common sequence `NoteOldRevision -> UpdateImpl -> NoteNewRevision`, with cleanup and initial-checkout helpers available to subclasses.
- XML-writing helpers emit update entries and increment per-status counters so callers can summarize updated, modified, and conflicting files.

## Dependencies
- Depends on `cmCTest`, `cmMakefile`, `cmUVProcessChain`, `cmXMLWriter`, `cmSystemTools`, and the inherited process/logging helpers from `cmProcessTools`.

## Integration Points
- Concrete VCS subclasses such as Git, SVN, CVS, HG, BZR, and P4 override the virtual methods declared in the header and reuse this shared scaffolding.
- The update command consumes its command-line recording, revision XML, and path counts.

## Risks
- The base class does almost nothing VCS-specific by itself, so missing overrides silently degrade behavior to “unknown VCS” logging.
- Command-line construction and working-directory selection are central risk points because wrong quoting or directories can poison every subclass.

## Test/Build Signals
- Signals include the logged command line, initial checkout logs, path-count increments, and XML entries written into `Update.xml` by callers.
