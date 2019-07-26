using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerManage : MonoBehaviour
{

    [SerializeField] float moveSpeed = 1000f;

    private Rigidbody2D rb;
    private Vector3 defaultScale;
    
    // Start is called before the first frame update
    void Start()
    {
        //ゲームプレイ中、頻繁に呼び出されるコンポーネントはstart内でキャッシュしておく
        //  毎回GetComponentすると負荷が高くなるため
        rb = GetComponent<Rigidbody2D>();
    }

   void Update()
   {
        //ジャンプ
        //AddForceは力を加える
        //Vector2は力の向き
        if (Input.GetKeyDown(KeyCode.Space))
        {
            rb2d.AddForce(Vector2.up * flap);
        }
　　　　　
　　　　 //左右方向移動
        float x = Input.GetAxisRaw("Horizontal");
        float y = Input.GetAxisRaw("Vertical");

        Vector2 direction = new Vector2(x, y).normalized;

        GetComponent<Rigidbody2D>().AddForce(direction * speed);
   }
    
}