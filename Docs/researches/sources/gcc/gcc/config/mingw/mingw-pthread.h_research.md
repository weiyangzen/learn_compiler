# Research: sources/gcc/gcc/config/mingw/mingw-pthread.h

## Purpose
This header switches MinGW targets to use the pthread library model by default.

## Important APIs/Data Structures
- The single contract is `#define TARGET_USE_PTHREAD_BY_DEFAULT 1`.

## Control Flow
Other MinGW target headers check `TARGET_USE_PTHREAD_BY_DEFAULT` to decide default preprocessor defines, library specs, and thread-model behavior. This file therefore influences later macro expansion rather than executing code itself.

## Dependencies
- Intended to be included by MinGW target configuration headers such as `mingw32.h`.

## Integration Points
- Affects `CPP_SPEC`, `LIB_SPEC`, and related thread-model logic in MinGW target definitions.
- Indirectly changes which builtin thread-model macro is emitted (`__USING_POSIXTHREAD__` in `mingw32.h`).

## Risks
- Because the effect is global and implicit, mixing this header with other thread-model mechanisms can create surprising defaults.
- The change is silent at compile time until specs or preprocessor output are inspected.

## Test/Build Signals
Signals include correct default thread-model defines and correct default link lines for MinGW targets without explicitly passing `-pthread`-style options.
