# azahar (fork) — contexto para Claude

Fork de [azahar-emu/azahar](https://github.com/azahar-emu/azahar), emulador de 3DS basado en Citra (C++, con app Android en Kotlin en `src/android/`). Se usa en Android con un control **GameSir G8**.

## Cambios propios

- **Autoconfiguración del GameSir G8** (PR #1, ya fusionado en `master` y en `build-apk`): cuando un G8 (vendor `0x3537`, o nombre con "GameSir" y "G8") manda entrada durante la emulación y no hay botones asignados, aplica el mapeo estándar (caras tipo Xbox, sticks, gatillos y cruceta como ejes HAT o botones) y muestra un aviso. Se aplica **una sola vez**, para respetar a quien borre el mapeo a propósito.
  - `src/android/app/src/main/java/org/citra/citra_emu/features/input/GamepadHelper.kt` (lógica y `detectDpadType()`, movida aquí desde `AutoMapDialogFragment.kt`)
  - `.../activities/EmulationActivity.kt` (dispara la autoconfiguración)
  - Texto del aviso en `res/values/strings.xml`, `values-es` y `values-b+es+419`.
- Rama `build-apk`: para compilar el APK con estos cambios.

## Reglas

- Mantener los cambios propios pequeños y aislados para poder traer las actualizaciones del proyecto original sin conflictos.
- Seguir el estilo y el formato del proyecto original (workflow `citra-format`); los textos nuevos con su traducción al español.
- Licencia GPLv2 del proyecto original: respetar encabezados de licencia (workflow `citra-license`).
- **No proponer estos cambios al proyecto original.** Su `AI-POLICY.md` prohíbe contribuciones escritas en buena parte con IA, y la autoconfiguración del G8 se hizo con Claude. Quedan solo en este fork.
