<div align="right">
  <code>kiryu, gunma, japan · 36.4050° N, 139.3306° E</code>
</div>

### `$ whoami`

**Umme Rubaiyat Chowdhury**  
Ph.D. Student in Intelligent Systems and Control · MEXT Scholar · [Gunma University](https://www.gunma-u.ac.jp/)  
`t252b606@gunma-u.ac.jp` · `ummerubaiyat.ju@gmail.com` · [Portfolio](https://ummerubaiyat.streamlit.app/)

---

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Researcher:
    affiliation: str = "Graduate School of Science and Technology, Gunma University"
    focus: tuple[str, ...] = (
        "3d_semantic_occupancy_prediction",
        "epistemic_uncertainty_quantification",
        "robust_computer_vision",
        "applied_statistics",
    )
    stack: dict[str, tuple[str, ...]] = field(
        default_factory=lambda: {
            "languages": ("Python", "SQL", "Java"),
            "dl_vision": ("PyTorch", "OpenMMLab", "TensorFlow", "Keras", "OpenCV"),
            "data_stats": ("Pandas", "NumPy", "Scikit-learn", "Matplotlib", "Seaborn"),
            "infra_docs": ("Docker", "Linux", "Git", "Hadoop", "LaTeX"),
        }
    )
    off_screen: tuple[str, ...] = (
        "bibliography",
        "dramatic_arts",
        "public_speaking",
        "painting",
        "wanderlust",
    )
